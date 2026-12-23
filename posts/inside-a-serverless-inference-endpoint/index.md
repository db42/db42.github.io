---
title: "Building your own inference API: what's actually inside a serverless endpoint"
description: "I built a small LLM serving stack to see what happens between a request and its tokens. Letting requests through instead of queueing them raised throughput 26x."
date: 2026-08-11
categories: [inference, performance]
---

LLM inference was a box I called and got tokens back from, and I had no mental
model of what happened in between.

I wanted to understand the whole workflow the way I understand any other API
call: what happens from the moment the request leaves your client to the moment
tokens come back.

This post is written for the engineer who is comfortable with systems but new to
inference, because that was me eight weeks ago.

## First, what's actually in there?

Before any of this made sense I had to sort out two things: what a generation
call physically does, and what the word "engine" means, because it's overloaded.

### One call, two very different phases

When you send a prompt and get text back, the model does two distinguishable
things:

**Prefill.** Your prompt is tokenized and run through the model in one pass. This
builds the **KV cache**, the intermediate attention state for every prompt token,
which subsequent steps read instead of recomputing. Prefill is one big
matrix-multiply over all your input tokens at once, so it is **compute-bound**
and its cost scales with prompt length.

**Decode.** Then the model generates one token at a time, autoregressively. Each
step reads the whole model plus the KV cache to produce exactly one token, appends
it, and repeats. Every step touches every weight, so decode is **memory-bandwidth
bound**, and its cost scales with output length.

```
prompt ──▶ [ PREFILL ]  one pass over all input tokens, builds KV cache
                │                                    compute-bound
                ▼
           [ DECODE ]  ──▶ token ──▶ token ──▶ token ──▶ ...
            one step per token, reads all weights each time
                                                  bandwidth-bound
```

It's okay if you don't understand it fully at this point.

Two phases, two different bottlenecks, and that split is why serving has two
headline metrics rather than one:

- **TTFT** (time to first token) is essentially prefill. It's what the user waits
  through before anything appears.
- **TPOT** (time per output token) is the decode step time. It's how fast text
  scrolls once it starts.

They can move independently, and later in this post they move in opposite
directions, which is the entire point.

### The layers, and who owns what

"Inference engine" gets used for several distinct things. Roughly:

| Layer | Does | Examples |
|---|---|---|
| **Array framework** | The math. Tensors on a device. | PyTorch, JAX, **MLX** |
| **Model runtime** | Loads weights, tokenizes, runs the prefill/decode loop, samples, manages KV cache | `mlx-lm`, llama.cpp |
| **Serving engine** | All of the above **plus** scheduling: batching many requests, KV allocation, preemption | **vLLM**, SGLang, TGI, TensorRT-LLM |
| **API / control plane** | HTTP, auth, rate limits, routing across replicas | your gateway, or the thing I built |

A **model runtime** knows how to run *a* request. A **serving engine** knows how to run
*many* requests against one GPU, which is a scheduling problem, not a math
problem.

`mlx-lm` is a model runtime. vLLM is a serving engine. I did not appreciate that
distinction when I started, and most of what follows is me discovering it the
expensive way.

## Part 1: Start on the laptop

First decision: don't rent a GPU yet. Rented GPUs bill by the minute and punish
you for thinking slowly, and I was going to be thinking very slowly.

Apple Silicon can serve models because the CPU and GPU share memory. No copying
weights across a PCIe bus, and a 32 GB machine can hold a model that would need a
dedicated card elsewhere.

For actually running one, the practical choice on a Mac is
[MLX](https://github.com/ml-explore/mlx), Apple's array framework, with `mlx-lm`
on top. llama.cpp is the alternative, but MLX has a clean Python API, which
mattered because I wanted to wrap it in a server, not use a CLI.

### Picking a model that fits

The arithmetic that governs everything downstream:

```
model size on disk ≈ parameters × bytes per parameter
```

At FP16 that's 2 bytes per parameter, so a 7B model is ~14 GB. Quantize to 4-bit
and it's ~3.5 GB. The quantization is why any of this fits on a laptop.

I picked `mlx-community/Qwen2.5-7B-Instruct-4bit`. Small enough to iterate on,
instruction-tuned so it behaves like a chat model, and the `mlx-community` org
publishes pre-converted MLX weights so there's no conversion step.

Serving it is four lines:

```python
import mlx_lm
model, tokenizer = mlx_lm.load("mlx-community/Qwen2.5-7B-Instruct-4bit")
text = mlx_lm.generate(model, tokenizer, prompt="Explain attention", max_tokens=150)
```

That works. It also tells you nothing, because one request at a time on your own
laptop has no queue, no contention, and no interesting behaviour.

### The first architecture

So I wrapped it. A Python worker owning the model, and a Rust process I called
`omnispan-engine` in front, doing intake and scheduling, talking over gRPC:

```
CLIENT ──gRPC──▶ omnispan-engine (Rust) ──gRPC──▶ WORKER (Python) ──▶ MLX ──▶ Qwen2.5-7B
                 request intake                   owns the model
                 scheduling policy                tokenizer + weights
```

Why two processes and two languages: the model has to be in Python because
that's where the runtimes live, and I wanted the scheduling logic somewhere I
couldn't accidentally make slow. Also I wanted to feel the RPC boundary, since
every real system has one there.

### Surprise 1: it crashes

I sent 10 concurrent requests. The worker died. Not an exception, a segmentation
fault, taking the process with it.

MLX's generation call isn't safe to invoke concurrently from multiple threads.
Calling it from 10 at once corrupts native state and the whole thing goes down.

This turned out to be the most useful bug in the project, because it forced the
question: **if the model can only handle one request at a time, what does the
layer in front of it do?**

Answer: it owns a queue. Requests arrive whenever they arrive, get queued, and a
scheduler loop feeds them to the worker one at a time. That is the entire reason
a serving engine exists in this configuration.

So I built it with three modes:

| Mode | Behaviour |
|---|---|
| `direct` | Call the worker immediately. Fine for one request, fatal for ten. |
| `queued` | One shared queue, one request in the worker at a time. |
| `micro_batch` | Wait a few ms, collect several requests, send them as a batch. |

### Surprise 2: batching works, and breaks measurement

`mlx_lm` has `batch_generate`, which runs several prompts together. Batching
helped a lot:

| Config | Throughput |
|---|---|
| `queued` (one at a time) | 71.7 tok/s |
| `micro_batch` (window 20 ms, batch 4) | **117.2 tok/s** |

About 1.6× for free. Great.

Then I tried to measure **TTFT**, time to first token, which is the metric that
decides whether a chat UI feels responsive. And I couldn't.

`batch_generate` blocks and returns finished strings. There is no per-request
"first token" event to observe, because there is no streaming at all. The
batching that bought throughput destroyed the ability to measure latency the way
users experience it.

That is the first real lesson: **static batching and streaming are mutually
exclusive.** You can group requests and get throughput, or stream tokens and get
latency visibility. On MLX you cannot have both.

Hold that thought. It's the whole story later.

### Where local ended up

```
bench.py ──▶ omnispan-engine (Rust) ──▶ WORKER (Python) ──▶ mlx_lm ──▶ Qwen2.5-7B-4bit
             direct/queued/              one model,
             micro_batch                 one process
```

Real results, real crash, real batching win. But a laptop can't tell you what
happens on a card built for this.

## Part 2: Renting a real GPU

Time to go to NVIDIA. I used [RunPod](https://runpod.io), which rents GPUs by the
minute.

GPU rental is expensive and the spread is wide. An H100 runs several dollars an
hour. I picked an **A40** because it was the cheapest thing available with enough
memory, around $0.40/hour.

Worth being clear about what that is: the A40 is a workstation-class card, 48 GB
of GDDR6 at **696 GB/s** of memory bandwidth. It is not what anyone builds an
inference product on. For comparison, an A100 80GB runs HBM2e at about
2,039 GB/s and an H100 at 3,350 GB/s, roughly 3x and 5x the A40. Since decode is
bandwidth-bound, that ratio translates almost directly into tokens per second.

That turns out not to matter here, because the A40's value is that its limits are
easy to calculate.

### Picking a model, again

Same arithmetic, more room. 46 GB usable means a 32B model at 4-bit (~19 GB)
fits with plenty left over for the KV cache. I used `Qwen/Qwen3-32B-AWQ`.

AWQ is a 4-bit quantization scheme. The important consequence isn't accuracy,
it's bytes, for a reason that becomes central later.

### The runtime changes everything

On Linux with NVIDIA, the choice is [vLLM](https://github.com/vllm-project/vllm),
and vLLM is a different kind of thing from `mlx_lm`. It has its own scheduler.

Specifically, it does **continuous batching**, and understanding the difference
between that and what I built on the laptop is the single most useful concept in
this whole area.

**Static batching** (what MLX does, what my `micro_batch` did) groups at the
*request* level:

```
collect 4 requests → run all to completion → return 4 finished strings
```

**Continuous batching** groups at the *token step* level:

```
step 1: [seqA, seqB, seqC, seqD] → one fused GPU kernel → 4 tokens, one per sequence
step 2: [seqA, seqB, seqC, seqD] → 4 tokens
        seqB finishes → evicted; new seqE joins mid-flight
step 3: [seqA, seqC, seqD, seqE] → 4 tokens
```

Every step emits one token for *every* active sequence. Sequences join and leave
between steps. Which means each token can be forwarded to its own stream
immediately.

So batching and streaming are not in tension after all. They're perpendicular:
the batch runs *across* sequences, the stream runs *along* one. My laptop
conclusion was true of MLX and false in general.

### Which raises an awkward question

If vLLM does the scheduling, what is omnispan-engine for?

That question took the rest of the project to answer, and the answer is the
finding I care about most.

## Part 3: Streaming, end to end

To measure TTFT properly I needed tokens flowing all the way to the client, not
just inside the worker.

That meant server-streaming gRPC through the whole stack: `SubmitGenerateStream`
on omnispan-engine, `GenerateStream` on the worker, one chunk per token, then a final
chunk carrying totals.

The mechanics differ per backend. MLX exposes `stream_generate`, a generator
yielding per token. vLLM has `AsyncLLMEngine`, whose `generate()` is an async
iterator. The worker wraps whichever one is loaded.

Two design details that turned out to matter:

**The stream holds its slot for its whole life.** Under the old queue, a request
occupied the worker for one call. A stream occupies it for every token it
produces. That distinction is what later cost me 26× throughput.

**Client disconnects have to propagate.** If the client hangs up, omnispan-engine
stops draining the worker so decoding can be abandoned. Otherwise you burn GPU
generating tokens nobody will read.

## Part 4: Instrumentation, or why one number lies

Here's the thing that made everything else legible.

TTFT is not one number. It is at least three, and they answer different
questions:

```
CLIENT          ◀── client TTFT ──────────────────┐   what the user actually feels
  │                                               │
omnispan-engine ◀── engine TTFT ─────────┐        │   dispatch to first token forwarded
  │                                      │        │
WORKER          ◀── worker TTFT ──┐      │        │   the model's own prefill time
  │                               │      │        │
vLLM ─────────────────────────────┴──────┴────────┘
```

I instrumented all three on the same request. The gaps between them are the
diagnosis, read outward from the model since that's the order time accumulates:

- **worker → omnispan-engine** gap is control-plane overhead. Mine was ~3 ms, so
  omnispan-engine was never the problem.
- **omnispan-engine → client** gap is queueing plus network. Mine was, at one point,
  **17 seconds.**

## Part 5: The measurement that reframed the project

Now the actual experiment. Same worker, same model, same load, 32 concurrent
streams. The only variable: omnispan-engine's admission policy.

First, what the gate actually is. There are **two schedulers at two layers**, and
they answer different questions:

```
CLIENT
  │  32 concurrent streams
  ▼
omnispan-engine         ← ADMISSION: "how many do I let through?"
  │                        queued = Semaphore(1)  → 1 at a time
  │                        direct = no limit      → all 32
  ▼
vLLM                    ← CONTINUOUS BATCHING: "of what I've been given,
     running set: [s1 s2 ... sN]   how do I interleave them across decode steps?"
     step k → one fused kernel → N tokens, one per sequence
```

omnispan-engine never batches anything. All it controls is **how many requests are in
flight at once**, and that sets an upper bound on the batch vLLM can assemble.
The batch actually running is the minimum of three limits:

```
effective batch = min( admitted concurrency,   ← omnispan-engine's gate
                       max_num_seqs,           ← vLLM's own cap, 256 by default
                       what fits in KV cache )
```

With the gate at 1, I am the binding constraint: vLLM's running set is
permanently one sequence and its batcher has nothing to interleave. Set the gate
high enough and one of the other two binds instead, at which point my gate stops
doing anything at all. That happens later in this post, and it is where the
control plane runs out of influence.

The other thing that matters: under streaming, a request holds its slot for its
**entire lifetime**, not just for a dispatch. So on a time axis the two modes look
like this:

```
gate at N=1                              gate open
t →  0s      50s     100s    159s        t →  0s   2s   4s   6s
s1  ████                                 s1  ████████████
s2      ████                             s2  ████████████
s3          ████                         s3  ████████████
...                                      ...   all 32 interleaved
s32                         ████         s32 ████████████
     ↑ s32 waits ~77s for its            ↑ every stream starts
       first token                         within ~334ms
```

| | gate at N=1 (`queued`) | gate open (`direct`) |
|---|---|---|
| Throughput | 32.9 tok/s | **859.9 tok/s** (26×) |
| Worker TTFT p50 | 48 ms | 330 ms |
| Client TTFT p50 | 76,845 ms | **334 ms** (230×) |
| TPOT p50 | 33.0 ms | 38.2 ms |
| Wall clock | 159 s | **6 s** |

Read the two TTFT rows again, because they move in opposite directions.

With the gate closed, **each individual request is faster**: the worker answers in
48 ms because that one sequence has the entire GPU. With the gate closed, **every
user is catastrophically slower**: 76.8 seconds, of which 76.79 seconds is
waiting in line.

I had built a careful queue, and the queue was the problem. It pinned vLLM's
batcher at batch size 1. Aggregate throughput collapsed to what a single sequence
can decode, and 31 requests sat idle behind one.

Meanwhile TPOT, per-token latency once streaming starts, barely moved: 33.0 to
38.2 ms while throughput went up 26×. That's continuous batching working. Thirty-two
sequences share each decode step, so per-token cost is nearly unchanged while
total output multiplies.

**The inversion, stated plainly:** limiting concurrency optimizes the request
you're looking at and destroys the population behind it. On MLX the gate was
mandatory, since concurrent calls segfault. On vLLM the same gate is a 26×
penalty. The right admission policy is a property of the runtime underneath, not
a default you pick once.

That is when omnispan-engine's real job became clear. It never was batching. With a
runtime that schedules, the control plane does **admission**: how many requests to
let through, and eventually which ones.

## Part 6: Finding the limit

If gating is bad, is unlimited best? I generalized the gate to
`MAX_CONCURRENT_STREAMS` and swept it.

| N | 1 | 8 | 32 | 64 | 128 | 256 | ∞ |
|---|---|---|---|---|---|---|---|
| tokens/s | 32.9 | 250.6 | 860.2 | 1,170 | **1,259** | 1,260 | 1,266 |
| TPOT p50 (ms) | 33.0 | 34.0 | **38.7** | 55.3 | 103.7 | 103.8 | 102.0 |

Two different curves bend at two different places:

- **Throughput saturates at N≈128.** Past that, my gate does nothing: N=256 and
  unlimited are identical, because vLLM's KV cache and its own `max_num_seqs`
  bind first. The control plane is out of influence.
- **TPOT starts degrading much earlier, around N≈32 to 64.** Flat to 32, then
  55 ms at 64, 104 ms at 128.

Which means throughput keeps improving well after per-token latency has started
falling apart, so the throughput-optimal setting and the SLO-optimal setting are
different numbers:

| Goal | Best N | Result |
|---|---|---|
| Max throughput | 128 | 1,259 tok/s, TPOT 104 ms |
| TPOT under 50 ms (about reading speed) | **32** | 860 tok/s, TPOT 39 ms |

68% of peak throughput to keep per-user latency usable. That tradeoff is the job.

### Why decode behaves this way

Recall that decode reads every weight in the model to produce each token. Put
the A40's numbers on that:

```
A40 bandwidth            696 GB/s
Qwen3-32B at 4-bit       ~19 GB
theoretical floor        19 / 696 = 27.3 ms per token
measured                 33 ms  →  ~83% of theoretical
```

The card was saturated. That single fact explains why batching is nearly free:
if you're already paying to read 19 GB for one sequence's token, the other 31
sequences ride along on the same read. You get 32 tokens for barely more than the
cost of one.

It also explains where the free lunch ends. Once you're bandwidth-bound and the
KV cache is filling, more concurrency stops helping and starts costing.

### So the whole job is picking one number

Step back and the control plane's entire influence collapses to choosing
**admitted concurrency** inside a bounded range:

```
1  ≤  admitted concurrency  ≤  min(max_num_seqs, what KV fits)
↑                              ↑
safety floor                   past here the gate is a no-op
```

Below 1 you have nothing; above the ceiling vLLM's own limits bind and my gate is
decoration. Everything interesting is in between.

Two things stop that from being a config value you set once.

**The optimum depends on what you're optimizing.** For this workload, admitted
concurrency of 128 maximizes throughput and 32 meets a 50 ms TPOT target. Same
curve, two answers, and which is correct depends on whether you're serving a chat
UI or a batch job.

**The optimum moves.** 128 was true for 13-token prompts and 150-token outputs on
one card. Longer prompts push it down, because prefill is compute-bound and
stalls decode for everyone sharing the batch. Longer outputs consume KV faster,
which lowers the ceiling itself. A number tuned on today's traffic is wrong on
tomorrow's.

So the honest version of this isn't a sweep result, it's a **controller**: admit
freely while KV pressure is low and latency is within SLO, throttle when either
breaches. vLLM exposes `gpu_cache_usage_perc`, which is the signal that actually
predicts saturation. Admitted concurrency becomes an output of that loop rather
than an input, the same way TCP derives its window from congestion signals
instead of a constant.

I haven't built that. It's the next thing.

## What I actually learned

**The serving layer does less than I assumed.** I expected the control plane to
be where the cleverness lives. With a modern runtime it isn't. Continuous batching, KV
allocation, and preemption all have to live where the KV cache lives. A control
plane above it can decide *who gets in and when*, and that's it. This is why the
industry consolidated on vLLM and SGLang rather than on smart gateways.

**Every serving metric is a stack of layers pretending to be one number.** TTFT
measured at the model and TTFT measured at the client differed by 230× on the
same request. Reporting one without the other is not a summary, it's a wrong
answer.

**Correct policy is backend-dependent, not universal.** The queue I built was
mandatory for one runtime and a 26× penalty for another. Anything that ships one
global default is wrong half the time.

**Static configuration is the wrong shape.** N≈128 was true for one workload
shape, on one card. Change prompt length and it moves. The right answer isn't a
better constant, it's a control loop reading KV pressure, which is what I'd build
next.

The code is at [github.com/db42/omnispan](https://github.com/db42/omnispan), with
the benchmark harness and raw artifacts. It is a lab, not a product. The point
was never the software; it was that after this, an inference system is no longer
a box I call.
