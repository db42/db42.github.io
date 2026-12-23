---
title: "A computer architecture refresher to optimize matrix multiplication"
description: "One small program, six versions: from 0.6 to 86 GFLOP/s on a single CPU core, looking at the code, the speed and the instructions at each step."
date: 2026-11-22
categories: [performance, inference]
image: "speed-by-step.png"
---

## Why a refresher first

I wanted to understand inference performance on edge devices (PC and mobile): why one build of a speech model runs four times faster than another, why the GPU sometimes loses to the CPU, what all those compiler flags really turn on.
Every answer kept coming back to things I last thought about in a comp architecture course: caches, registers, pipelines, instructions.

So before any talk of models, this post is a refresher on computer architecture, told through one small program: a matrix multiply.
We start with the textbook version and speed it up one step at a time, looking at the code, the speed, and the instructions the CPU runs.
First we see how far the compiler can take us.
Then we write our own assembly (aka kernel) and try to beat it.

## Matrix multiply is behind it all

Almost all the arithmetic in a neural network is matrix multiplication.
A speech model like Whisper does about 50 billion multiply-adds to transcribe one clip, and nearly all of them sit inside matrix multiplies.

Many people think running a model needs a GPU.
It does not.
GPUs are built for this kind of work: thousands of simple cores doing the same multiply-add on different numbers.
But a CPU can run the very same matrix multiplication, just with fewer, more general cores.
On phones and laptops the CPU is often the practical place to run a model, so it pays to know how fast it can go.

## The workload: one matrix multiply

For this post, a neural network is a long chain of matrix multiplications; everything else it does is small next to them.
So we focus on one operation: C = A x B.

Each element of C is a dot product: row i of A times column j of B, multiplied pairwise and added up.

```text
C[i][j] = A[i][0]*B[0][j] + A[i][1]*B[1][j] + ... + A[i][N-1]*B[N-1][j]
```

**Counting the work.**
For N x N matrices there are N x N outputs, each needing N multiply-adds, so N³ in all.
One multiply-add is two floating point operations (FLOPs), a multiply and an add.
Speed is reported in GFLOP/s, billions of FLOPs per second.
A 512 x 512 multiply is 134 million multiply-adds, or 0.27 GFLOP.

**The benchmark.**
Do C = A x B many times, for about one second.
A and B are 512 x 512 matrices of random 32-bit floats.
The first multiplication only warms up the cache and is not timed.
Speed is 2 x 512 x 512 x 512 FLOPs divided by the time for one multiplication, and every result is checked against step 0’s answer.

In C:

```c
#define N 512

void matmul(const float *A, const float *B, float *C);   // the part we keep rewriting

int main(void) {
    float *A = malloc(N * N * sizeof(float)), *B = ..., *C = ..., *ref = ...;
    for (int i = 0; i < N * N; i++) {                    // random values in [-0.5, 0.5)
        A[i] = (rand() % 1000) / 1000.0f - 0.5f;
        B[i] = (rand() % 1000) / 1000.0f - 0.5f;
    }
    matmul_textbook(A, B, ref);                           // step 0's answer is the reference

    matmul(A, B, C);                                      // warm up caches and clocks
    int reps = 0;
    double t0 = now(), t;
    do { matmul(A, B, C); reps++; } while ((t = now() - t0) < 1.0);   // run for about 1 s

    double sec = t / reps;
    printf("%.2f ms  %.1f GFLOP/s\n", sec * 1e3, 2.0 * N * N * N / sec / 1e9);
    // ...then compare C with ref, element by element
}
```

Only `matmul` changes from step to step.
The timing, the data and the check stay the same, so any difference in speed comes from the loop itself.

## Start with the Hello World

We run everything on one core of an Apple M1 Max laptop: a 64-bit Arm CPU core at about 3.2 GHz, with code compiled by clang.
At its best, one such core does about 100 GFLOP/s of 32-bit float maths, which gives us a ceiling to compare against.

Straight from the definition: each output element is the dot product of a row of A and a column of B.

```c
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++) {
        float acc = 0.0f;
        for (int k = 0; k < N; k++)
            acc += A[i*N + k] * B[k*N + j];
        C[i*N + j] = acc;
    }
```

With no optimization (`-O0`), the compiler keeps every variable in memory, not in registers.
Each pass through the inner loop loads `acc`, `i`, `j` and `k`, does one multiply-add, and stores them back.
Most instructions are bookkeeping.

To compile and run it:

```bash
clang -O0 matmul.c -o mm_O0 && ./mm_O0
```

| build | time | GFLOP/s |
|---|---:|---:|
| clang -O0 (no optimization) | 466 ms | 0.6 |

## Step 1: ask the compiler to optimize

Same code, compiled with `-O3`.
Now `acc` and the loop counters live in registers, and the inner loop shrinks to a few instructions around one multiply-add (`fmadd`).
That makes it 3x faster:

| build | time | GFLOP/s |
|---|---:|---:|
| clang -O3 | 145 ms | 1.8 |

But 1.8 GFLOP/s is under 2% of the core’s peak.
Two things hold it back:

- **Each add waits for the one before it.**
  `acc += ...` is a chain: each add needs the result of the one before.
  A multiply-add takes about 4 cycles to finish, so the loop does one every 3 to 4 cycles, while the core could start four per cycle. 1.8 GFLOP/s works out to one multiply-add every 3.6 cycles at 3.2 GHz.
- **The compiler may not break the chain.**
  It could keep four separate partial sums and add them at the end, but floating point addition is not associative: (a + b) + c can round differently from a + (b + c).
  Reordering would change the answer, so the compiler leaves the loop alone.

A third problem comes from how the matrices sit in memory.
Each is one flat array, stored row by row: element (i, j) of A is at `A[i*N + j]`.
Walking along a row reads neighbouring addresses.
Walking down a column jumps 2 KB per step, and `B[k*N + j]` walks down a column.
Memory arrives in 64-byte cache lines (16 floats), and this loop uses just one float from each.
The M1's large caches hide most of that cost here; a smaller core would suffer more.
The next step fixes both the chain and the memory order with one swap.

## Step 2: swap two loops

Swap the `j` and `k` loops.
The maths is identical, every multiply-add still happens exactly once, but the order changes:

```c
memset(C, 0, sizeof(float) * N * N);
for (int i = 0; i < N; i++)
    for (int k = 0; k < N; k++) {
        float a = A[i*N + k];                 // one number of A, reused N times
        for (int j = 0; j < N; j++)
            C[i*N + j] += a * B[k*N + j];     // walks along a row of B and of C
    }
```

Instead of finishing one output element at a time, we take one number from A and add “that number times a whole row of B” into a whole row of C.
Row i of C builds up over 512 passes.

| build | GFLOP/s |
|---|---:|
| ijk, -O3 (step 1) | 1.8 |
| ikj, -O3 -fno-vectorize | 6.0 |

`-O3` would normally also apply the trick from step 3 to this loop; `-fno-vectorize` holds it back, so we see the swap on its own.
Two things got better:

- **Memory is read in a straight line.**
  `B[k*N + j]` and `C[i*N + j]` now move one float at a time, so every 64-byte cache line that arrives is used in full, 16 floats for one fetch.
  The hardware prefetcher sees the straight line and fetches ahead.
- **The chain is gone.**
  `C[j]` and `C[j+1]` are separate numbers, so nothing waits on anything.
  The core keeps several multiply-adds in flight at once.

The new limit is the bookkeeping around each multiply-add: load B, load C, multiply-add, store C.
At 6 GFLOP/s that is about one multiply-add per cycle.
More important, neighbouring iterations are now independent, which is what the next step builds on.

## Step 3: let the compiler use SIMD

So far, every instruction in our loops has done one calculation: one multiply-add on one pair of numbers.
Modern processors, CPUs included, can also do several calculations in a single instruction.
That is SIMD, Single Instruction, Multiple Data: one instruction applies the same operation to a small group of numbers at once.

Step 2 made neighbouring iterations independent, so now the compiler can use it.

**SIMD on Arm.**
Arm’s SIMD unit is called NEON.
Its registers are 128 bits wide, so one register holds 4 floats.
To vectorize a loop means to rewrite it so each instruction handles several iterations at once.
A simple example:

```text
// one at a time: 4 instructions, 4 multiply-adds
c0 += a * b0
c1 += a * b1
c2 += a * b2
c3 += a * b3

// SIMD: 1 instruction, 4 multiply-adds
fmla.4s  v5, v1, v0[0]     // [c0 c1 c2 c3] += [b0 b1 b2 b3] * a
```

Register `v1` holds four numbers of B, `v5` holds four numbers of C, and `v0[0]` is the single number `a`, copied to all four lanes.

In step 2’s loop the four c’s are neighbours in a row of C and the four b’s are neighbours in a row of B, so one load brings in all four.
The compiler also unrolled the loop: each pass does four of these instructions, 16 floats.
Around them it still loads C from memory and stores it back, because that is what our C code says to do.

Same code as step 2, compiled with plain `clang -O3` (no `-fno-vectorize`):

| build | GFLOP/s | fmla.4s in binary |
|---|---:|---:|
| ikj, -O3 -fno-vectorize | 6.0 | 0 |
| ijk, -O3 | 1.8 | 0 |
| ikj, -O3 | 26.3 | 136 |

The result is 26.3 GFLOP/s, 4.4x over step 2 and 44x over step 0, and we have not written a single special instruction.

The ijk loop gains nothing from SIMD.
Its `acc +=` chain is one sum, and splitting it across lanes changes the rounding, so the compiler refuses.
Even with `-ffast-math`, which allows that, ijk only reaches 3.1 GFLOP/s: the four floats of B it needs sit 2 KB apart down a column and cannot be loaded together.
SIMD needs both independent iterations and neighbouring data.

## Step 4: cache blocking, a prediction that failed

The classic next step is cache blocking: work on 64 x 64 tiles, so the piece of B in use (16 KB) stays in the fast L1 cache while it is reused, instead of the whole 1 MB of B streaming past for every row.
Still plain C; the compiler vectorizes it the same way.

```c
for (int ii = 0; ii < N; ii += 64)
  for (int kk = 0; kk < N; kk += 64)
    for (int jj = 0; jj < N; jj += 64)
      for (int i = ii; i < ii + 64; i++)
        for (int k = kk; k < kk + 64; k++) {
          float a = A[i*N + k];
          for (int j = jj; j < jj + 64; j++)
            C[i*N + j] += a * B[k*N + j];     // the same ikj line, on a tile
        }
```

| size | ikj | blocked | size of B |
|---|---:|---:|---|
| N = 512 | 26.3 | 27.2 | 1 MB |
| N = 1024 | 25.1 | 31.9 | 4 MB |
| N = 2048 | 24.5 | 25.7 | 16 MB (more than the 12 MB L2) |

I expected blocking to start winning once B no longer fit in the cache.
It did not: ikj holds about 25 GFLOP/s even at 16 MB.
So cache misses were never what limited it; the M1 streams B from memory fast enough to keep up.

The real limit is in the instructions the compiler wrote for step 3.
Each `fmla.4s` comes with two loads (4 floats of B, 4 of C) and half a store (C written back).
At 26 GFLOP/s the core finishes about one `fmla.4s` per cycle, though it can start four; the rest of each cycle goes to moving C in and out of registers.
Blocking changes which cache those loads hit, not how many there are, so it cannot help here.

The lesson: the explanation that sounds right (the cache is too small) was not the one that was true (too many loads and stores per multiply-add).
Measuring at a second size is what told them apart.

## Where the compiler stops

Without writing a single special instruction we went from 0.6 to about 26 GFLOP/s, 44x, using only the compiler and the shape of our loops.

| step | change | GFLOP/s | what it fixed |
|---:|---|---:|---|
| 0 | textbook loop | 0.6 |  |
| 1 | turn on -O3 | 1.8 | variables move into registers |
| 2 | swap two loops | 6.0 | straight-line memory, no chain |
| 3 | allow SIMD | 26.3 | 4 floats per instruction |
| 4 | cache blocking | 27.2 | nothing much on this chip |

The compiler stops here for a reason.
It will reorder instructions, unroll, and vectorize a loop it can prove safe, but it will not restructure the algorithm.
Step 3’s inner loop still loads and stores C on every pass, because that is what our C code says to do.
To do better, we have to write the assembly ourselves.

## Step 5: write our own assembly (aka kernel)

So far the compiler wrote all the assembly.
In this step we write it ourselves and try to beat it.
A small hand-tuned routine like this is called a kernel.

The idea: the fastest memory a CPU has is not a cache, it is its registers.
So we keep a small block of C in registers for the whole k loop, and write it to memory only once at the end.
That block is called a register tile.

We compute C in blocks of 4 rows x 16 columns: 64 floats, which is 16 NEON registers of 4 floats each.
Instead of typing raw assembly, we use intrinsics: C functions that each turn into about one assembly instruction.
We choose the instructions; the compiler only picks which registers to use.

```c
for (int i = 0; i < N; i += 4)
  for (int j = 0; j < N; j += 16) {
    float32x4_t c00 = vdupq_n_f32(0), c01 = ..., c33 = ...;   // 16 accumulators
    for (int k = 0; k < N; k++) {
      const float *b = &B[k*N + j];
      float32x4_t b0 = vld1q_f32(b), b1 = vld1q_f32(b + 4),
                  b2 = vld1q_f32(b + 8), b3 = vld1q_f32(b + 12);   // 16 floats of B
      float a0 = A[(i+0)*N + k], a1 = A[(i+1)*N + k],
            a2 = A[(i+2)*N + k], a3 = A[(i+3)*N + k];              // 4 numbers of A
      c00 = vfmaq_n_f32(c00, b0, a0);  c01 = vfmaq_n_f32(c01, b1, a0);   // every (a, b) pair:
      ...                                                                // 16 fmla in all
      c33 = vfmaq_n_f32(c33, b3, a3);
    }
    vst1q_f32(&C[i*N + j], c00);  ...                // store the 64 results once
  }
```

It is still the ikj idea, one number of A times a stretch of a row of B, but done for 4 rows at once.
Each register of B is used 4 times, once per number of A, and each number of A is used 4 times.

In the assembly, each pass of the inner loop now loads 16 floats of B and 4 numbers of A, then runs 16 `fmla.4s` instructions: 64 multiply-adds, all into registers.
Nothing is stored until the k loop ends.
In step 3, every `fmla.4s` needed two loads and half a store around it.
Now it needs under half a load and no store, so the core spends its cycles on multiply-adds instead of moving C in and out of memory:

|  | step 3 (compiler) | step 5 (our tile) |
|---|---:|---:|
| fmla.4s per pass | 4 | 16 |
| loads per fmla.4s | 2 | 0.375 |
| stores per fmla.4s | 0.5 | 0 |
| fmla.4s per cycle | about 1 | about 3.4 |
| GFLOP/s | 26.3 | 86.2 |

Our kernel runs at 86 GFLOP/s, 3.3x the compiler’s step 3, and about 85% of what one core can do.
The answer is bit-identical to step 3, because each output still adds its 512 terms in the same order; only which outputs are worked on together changed.

Why a 4 x 16 tile and not bigger?
Because of the 32 NEON registers: 16 accumulators, 4 for B and a few for A fill most of them.
A bigger tile would need more accumulators than exist, the compiler would start spilling them to memory, and we would be back to loads and stores.
Choosing the tile to fit the register file is one of the main design decisions in every fast matrix multiply library.

## What we learned

Six versions of the same code ran from 0.6 to 86 GFLOP/s on one core, with the same answer every time.

**The algorithm matters more than the maths.**
Every version does the same 134 million multiply-adds.
What changed is how the work is arranged: the order of the loops, which numbers are used together, and where they sit while we use them.
That alone made a 140x difference.

![One M1 Max core, November 2026. Peak is from the core's specs, not measured.](speed-by-step.png){fig-alt="Bar chart of speed in GFLOP/s by step: textbook 0.6, -O3 1.8, swap loops 6.0, SIMD 26.3, cache blocking 27.2, our kernel 86.2, against a peak of about 100."}

- **Count the work.**
  FLOPs divided by time gives a speed you can compare with the chip’s peak.
- **Let the compiler help.**
  `-O3` gave 3x for free.
- **Memory order matters.**
  Reading memory in a straight line gave 3.3x and made SIMD possible.
- **SIMD does several numbers at once.**
  The compiler used it for 4.4x.
- **Registers are the fastest memory.**
  Keeping results in registers gave another 3.3x.
- **Measure, don’t guess.**
  Cache blocking should have helped.
  It didn’t.

## Libraries that do this for you

In everyday work, nobody writes a kernel like step 5.
Matrix multiply is so common that it has a standard interface, BLAS (Basic Linear Algebra Subprograms), and there are tuned libraries behind it: OpenBLAS and BLIS (open source, for many CPUs), Intel’s MKL, and Apple’s Accelerate.
Inside, they do what we did in steps 2 to 5 and more: register tiles sized for each chip, copying blocks of A and B into a cache-friendly order, using all the cores, and using the newest instructions the chip has.
They check which chip they are running on and pick the right code.

Most AI and ML work is written in Python.
Python itself is far too slow for loops like ours, slower even than step 0, so Python libraries do the maths in compiled code and Python only gives the orders. numpy is the base of that stack.
Here is step 0 in plain Python, next to numpy:

```python
# plain Python: the textbook loop, run one number at a time by the Python interpreter
C = [[0.0] * N for _ in range(N)]
for i in range(N):
    for j in range(N):
        acc = 0.0
        for k in range(N):
            acc += A[i][k] * B[k][j]
        C[i][j] = acc

# numpy: one line, handed to a tuned library written in C and assembly
import numpy as np
C = A @ B          # A and B are numpy arrays
```

The numpy line hands the multiply to whichever BLAS library numpy was built with: Accelerate on a Mac, usually OpenBLAS on Linux and Windows.
PyTorch does the same on the CPU, and switches to the GPU’s own library when the data lives on the GPU.

On a Mac, numpy’s `A @ B` on the same 512 x 512 matrices takes 0.15 ms: about 1,850 GFLOP/s, 21x our kernel.
This is powered by a matrix unit Apple built next to the CPU cores, which Apple does not let us program directly.
