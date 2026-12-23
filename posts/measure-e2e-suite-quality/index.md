---
title: "How to measure the quality of your E2E suite"
description: "Code coverage is the bare minimum. A better signal is how many bugs the suite catches before merge, and how you count them."
date: 2026-12-12
categories: [testing, AI agents]
---

Automated tests have always been essential part of software development.

Pyramid would look like: UTs at the bottom, ITs at the middle and E2Es at the top.

With AI writing code and writing lots of it, people have started to see that [inverting this pyramid](https://x.com/icookandcode/status/2106379155524788362) is more helpful. 

UTs are helpful for narrow changes and had relatively more value pre-AI since humans would make lots of small changes as well.

With Agents, are you even leveraging AI if you aren't [rewriting your app in Rust](https://x.com/AnthropicAI/status/2125627317263466739)?
Jokes aside but AI code changes do touch more surface area and therefore, E2Es are the only guardrail sitting between a code change and a regression.

Combine this with the fact that you can ask agent to write a E2E test harness, most of the teams have started to rely and invest more in the E2Es to left shift quality.
This is a welcome shift.

But how do you make sure you are making the most out of your E2Es?

## Code coverage
First is tracking code coverage for your E2Es.
This is bare minimum.
Similar to how you track code coverage of UTs, track it for E2Es and keep pushing it higher. 

Once you start measuring, you can then use coding agents to write more tests in components with low coverage.
This is a low hanging fruit and you might discover some bugs with this exercise alone.

## Define and start measuring the outcome metric
Goal of a E2E test harness is to detect bugs during the development phase.
That's how you left shift quality - discover bugs during development before you ship a feature to the customers.

Eventual outcome is to reduce customer found bugs.
However that can be a lagging indicator and there could be other factors influencing it e.g. rollout plans, prod observability etc. So we need a faster signal - how many bugs does the harness catch before merge? 

bugs captured ratio = count of PRs where E2E pipeline detected bugs / total PRs merged

The pipeline can be run either as part of your per-commit or CI.

Without a number like this, it is easy to keep adding tests that never catch anything.

It's important to measure this number correctly.
When you measure "bugs-captured-in-PRs" on per-commit runs, use a simple rule.
Count a PR only if a test failed, and the same test passed after the author changed the code (not test) in the PR.
"Changed" means the PR's own diff changed.

This rule leaves out failures caused by infra problems or a broken base branch.
It also leaves out fixes that modifies the test itself.

## How to act on these numbers
On its own, a low bugs caught ratio does not mean weak tests, because the PRs may simply have had fewer bugs.

Read it together with the real outcome, customer-found bugs:

- Low ratio, few customer-found bugs: the code is in good shape, and the suite is doing its job.
- Low ratio, many customer-found bugs: bugs are getting past the suite.
  Check which areas the customer-found bugs come from, and add tests there.
- High ratio, many customer-found bugs: the suite catches a lot, but not everything.
  Review the testing suite along with other stages in your SDLC cycle.
- High ratio, few customer-found bugs: the suite is catching bugs before customers do.
  This is where you want to be.

## What our number looks like
It's still early to comment on the trend.
But our bugs caught ratio moves between 5% and 10% from week to week.
I don't know if it can be better but devs are liking this so far.
If you are tracking something similar, I'd love to know how do you measure the success of your E2E suite and how does that number look like.

I'll share what I hear in a follow-up post, along with how we build a better test harness and how to actually write tests that catch more: testing across a feature matrix of workflows, flags and user types, and entering each feature through every path a user can take.
