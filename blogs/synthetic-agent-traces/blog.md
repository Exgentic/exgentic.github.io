---
title: "When Real Agent Traces Aren't Enough"
subtitle: "Realistic, controllable synthetic agent workloads for LLM serving: what today's generators keep, and what's still missing."
author: TBD
date: 2026-12-16
reading_time: 14 min
slug: synthetic-agent-traces
---

An agent trace records the requests an AI agent sent to a model: when they arrived, how long they were, and often their content or which earlier requests they repeat. Teams use agent traces to improve and size inference platforms such as llm-d and vLLM for agent workloads. They use them to understand the workload, to try out designs in simulators without GPUs, and to replay load against real servers.

This post focuses on **replay**: resending the recorded requests to a live server, with their original timing and order, to measure how it performs on agent traffic.

Traces come from two main sources. **Production traces** come from real users and are usually shared as metadata only: timestamps, token counts, sometimes block hashes. **Benchmark traces** come from agents solving benchmark tasks and include the full content. Now and then you may even find a real trace with everything in it. In an earlier post, [From agent traces to replay](https://llm-d.ai/blog/from-agent-traces-to-replay), we compared the public agent traces and the ways to replay them. This post is about what to do when they aren't enough.

## A complete trace may still be the wrong one

A trace that is complete and realistic still may not be the one you need. The problem isn't missing fields. It's that the behavior you want to test isn't in it.

Say you're improving how the router handles subagents. When an agent launches several subagents at once, they all start with the same system prompt and tool definitions, so sending them to the same server reuses the cache. To test this, you need sessions where agents launch many subagents in parallel. If the agents in your traces rarely do that, no amount of detail in the traces helps.

When real traces don't have the behavior, you can generate it. With a synthetic trace, you choose how often agents launch subagents, and how many at a time.

Teams also generate traces for other reasons: when they have no traces at all, or when they need more load than a recording gives. We focus on the case where the behavior is missing, because that's where a synthetic trace must be both **controllable** and **realistic**.

> Real and benchmark agent traces are the gold standard, but they can't be adjusted. Synthetic traces fill that gap, but only if everything else in them stays realistic.

## What makes a synthetic trace realistic

Controlling one property isn't enough. The rest of the trace must still look like real agent traffic, or the results won't carry over to production. A serving system reacts to everything in the trace: the content, how prompts share prefixes, how sessions grow and branch. If those are wrong, a feature can look much better or much worse than it really is.

This has already happened:

- A prompt-rewriting fix cut prefill time 3.9-5.0× on synthetic code, but only 1.14-1.22× on real code ([Malvankar and Castro, 2026](https://arxiv.org/abs/2612.11419)).
- AgentPerfBench compared synthetic coding-agent traces with real replay. With matching lengths but no shared prefix, end-to-end latency was off by 31% on deep turns. Adding a shared prefix brought the error down to 3% ([AgentPerfBench](https://arxiv.org/abs/2609.34683), App. B.1; a small setup with an 8B model).
- Systems tested on synthetic workloads tend to report cache hit rates above 80%, while Alibaba's production traces reach only 54-62%, even with an unlimited cache ([Wang et al., ATC'25](https://arxiv.org/abs/2506.02634)).

For the subagent example: if the subagents' prompts don't share text the way real ones do, the routing results mean little, even if the number of subagents is exactly right.

**Content matters most.** Many generators fill prompts with random tokens or filler text of the right length. But the model under test reads each prompt and answers it. With meaningless content it answers nonsense, so its output lengths and tool calls are wrong. Since agents feed each answer into the next prompt, the error grows over the session. A realistic synthetic trace needs semantic content: a real task, like a code change or a research question, that the model can actually work on.

### Five things a serving system reacts to

| Dimension | What it is | What it stresses |
|---|---|---|
| Content | the actual words | tokenization, chat templates, MoE expert routing, speculative-decoding acceptance |
| Timing | arrivals and concurrency | batching, autoscaling, admission control |
| Prefix reuse | shared leading text, within and across sessions | prefix cache, cache-aware routing |
| Think time | pauses between calls, from sub-second tool calls to overnight breaks | eviction, KV offload tiers, cache TTLs |
| Subagents | parallel child agents, and who waits for whom | burst concurrency, tail latency on the critical path |

Some numbers show why each of these matters for agents:

- **Agents resend the whole conversation on every call.** In public Claude Code traces, each main-agent call repeats 97.5% of the previous one exactly, so the prefix cache decides speed and cost ([Malvankar and Castro](https://arxiv.org/abs/2612.11419)). When all 393 public sessions share one 4M-token cache, the hit rate falls from 98% to 59%, and 96% of that loss is eviction.
- **Pauses decide whether the cache is still warm.** In GitHub Copilot's coding-agent data, the cache hit rate is at least 95% after a pause under 2 minutes, about 70% around 5 minutes, and under 5% after more than 10 minutes ([Liu et al.](https://arxiv.org/abs/2608.00101), v2, §4.3).
- **Production agent traffic confirms it.** Across 35,037 coding sessions behind a 5-minute cache timer, 59.4% lost their cache at least once, and those evictions caused 55.9% of all cache-write tokens ([AgentSysBench](https://arxiv.org/abs/2608.15127), §7.2).
- **Reuse comes from several places.** Shared system-prompt blocks alone are about 18% of block lookups ([Liu, Yu, Yang](https://arxiv.org/abs/2609.28870)). Context edits are only 4% of step transitions, but 62.5% of new prefill ([FreeInference](https://arxiv.org/abs/2612.11778)).

## How synthetic traces are generated today

We looked for tools that generate agent traces for serving. They fall into three kinds, plus a fourth that is still mostly an idea.

- **Rule-based generators.** You set turns, tool loops, fan-out and pause lengths, and the tool builds the sessions. No recording is needed, and the knobs are set by hand. Examples: [inference-perf's synthetic agentic generator](https://github.com/kubernetes-sigs/inference-perf/blob/main/docs/synthetic_agentic.md), [AIPerf's Agentic Code Generator](https://github.com/ai-dynamo/aiperf/blob/main/docs/tutorials/agentic-code-generator.md), [GuideLLM](https://github.com/vllm-project/guidellm), [BLIS](https://github.com/inference-sim/inference-sim), and the [vLLM](https://github.com/vllm-project/vllm/tree/main/benchmarks/multi_turn) and [SGLang](https://github.com/sgl-project/sglang/blob/main/benchmark/hicache/bench_multiturn.py) multi-turn benchmarks.
- **Learn from logs.** Fit length and arrival distributions to real logs, then sample new requests. Either you provide the logs ([Dynamo's datagen](https://github.com/ai-dynamo/dynamo/tree/main/benchmarks/prefix_data_generator)), or the tool comes with its own models ([ServeGen](https://github.com/alibaba/ServeGen) ships models fitted on Alibaba's traffic, without the fitting code). Each request is drawn independently: there are no sessions, think times or tools.
- **Transform a recording.** Rescale a recorded trace, for example speed it up or put it on a new arrival pattern: [AIPerf's Synthesizer](https://github.com/ai-dynamo/aiperf/blob/main/docs/api/synthesis.md) and [XPerf](https://arxiv.org/abs/2608.20370). These keep what was recorded, but don't invent new sessions, so they can't add a behavior that isn't there.
- **Ask an LLM or an agent to write the traces.** An LLM writes realistic text, but timing, reuse and think time must come from somewhere else, and every trace costs LLM calls. LLM-generated agent traces are already used to train agents, but we found no tool that does this for serving, and no study that checks whether such traces are realistic for it. A close cousin is running real agents on benchmark tasks: the content is real, but benchmark sessions are about 9× shorter than human-driven ones and need far less cache retention ([FreeInference](https://arxiv.org/abs/2612.11778)).

Other fields have gone further. GANs and RNNs already generate realistic network and cloud workloads ([DoppelGANger](https://arxiv.org/abs/1909.13403); [Bergsma et al., SOSP'21](https://dl.acm.org/doi/10.1145/3477132.3483590)). We found none applied to LLM-serving or agent traces.

### What each tool keeps

The first five columns are the five things a serving system reacts to. The last three show what each tool needs, what it produces, and how it was checked.

● kept · ◐ partly, or only in some modes · ○ not kept

| Tool | Content | Timing | Prefix reuse | Think time | Subagents | &nbsp;&nbsp;&nbsp; | Input | Output | Checked against real traces? |
|---|---|---|---|---|---|---|---|---|---|
| **Rule-based** | | | | | | | | | |
| inference-perf | ● a realistic task the model can answer | ◐ set in config | ◐ growing history plus a shared system head | ◐ two hand-set distributions | ● fan-out tree | | config | replays directly; can also export a file | yes: distributions compared with real traces |
| AIPerf Agentic Code Gen | ○ block hashes | ◐ set in config | ● prefix layers, global shared prefix | ◐ agent and human delay mix | ○ linear sessions only | | config | file (Mooncake JSONL), replayable in AIPerf | checks its own output |
| GuideLLM | ○ filler text | ◐ rate profiles | ◐ growing history plus shared system prefixes | ◐ one hand-set delay per conversation | ◐ parallel branches that merge back | | config | replays directly | none found |
| BLIS | ○ none (simulator) | ◐ hand-set arrival process | ◐ shared prefix groups plus growing context | ◐ one constant per client | ○ | | config | used inside the simulator | simulator accuracy, not the trace |
| vLLM multi-turn | ◐ text from a book file | ◐ | ◐ per-conversation prefix | ○ not in docs | ○ | | config and a text file | replays directly | vs its own config |
| SGLang multi-turn | ○ random or ShareGPT | ◐ request rate, clients | ◐ growing history | ○ not in docs | ○ | | CLI flags | replays directly | vs its own config |
| **Learn from logs** | | | | | | | | | |
| Dynamo datagen | ○ | ● fitted arrivals | ◐ fitted prefix tree | ○ no sessions | ○ | | your logs (100Ks of requests) | file (Mooncake JSONL) | mean lengths |
| ServeGen | ○ | ● fitted arrivals | ○ | ○ no sessions | ○ | | bundled Alibaba models | request list in Python | a real downstream test |
| **Transform a recording** | | | | | | | | | |
| AIPerf Synthesizer | ○ hash blocks | ◐ rescaled | ◐ as recorded, can be scaled | ◐ as recorded | ○ | | a Mooncake JSONL trace | applied in memory during a run | none built in |
| XPerf | ● exact recorded tokens | ◐ new arrival patterns | ● as recorded | ◐ tool durations as recorded | ● recorded call graphs | | recorded agent traces | replays directly | replay fidelity (§5.3); code not yet released |
| **LLM-based** | | | | | | | | | |
| no tool yet | ● realistic text | depends on the prompt | depends on the prompt | depends on the prompt | depends on the prompt | | prompts or tasks | n/a | none found for serving |

All of these run on a CPU with no LLM calls, except LLM-based generation. The real cost is human: setting the knobs and writing the content.

No tool keeps all five realistic. The transforms come close, but only for the behavior that was already recorded. Among the generators, inference-perf comes closest: it keeps content and subagents, and its prefix reuse is built from the session itself. Timing and think time are still set by hand.

*Disclosure: inference-perf's synthetic agentic generator was built by our team. The cells above are based on each tool's public docs, code and papers as of December 2026.*

## How fidelity is checked today

How do you know a synthetic trace is "realistic enough"? Most tools compare histograms of lengths and arrival gaps, using KS distance, percent error or means. Our own paper does the same, with a noise floor from comparing real traces with each other ([Gretz et al.](https://arxiv.org/abs/2611.25905)). But matching every histogram can still give a very different cache pattern.

Few studies run a cheaper workload and the real one through a server and compare the **decision**:

- In ServeGen, a naive generator under-provisioned the fleet by 50%: 12 instances instead of 25 ([Xiang et al., NSDI'26](https://arxiv.org/abs/2505.09999), §6.3).
- In our paper, models on captured agent workloads reached about half the concurrency that public traces suggested ([Gretz et al.](https://arxiv.org/abs/2611.25905)).
- A small study (two 7B models, math-problem chains, not agents) found that flattening multi-call apps into independent requests allowed up to 31 percentage points of extra selection loss, while a replay that kept the call dependencies showed none, though the study's preregistered average-harm test failed ([Pathak](https://arxiv.org/abs/2612.04608)).

Simulator-accuracy claims, such as those of [Vidur](https://arxiv.org/abs/2405.05465), BLIS and XPerf, validate the simulator, not the trace.

Web caching has a stronger test: a synthetic trace is valid if it gives the same hit rates as the real one in a cache simulation ([TRAGEN, IMC'21](https://dl.acm.org/doi/10.1145/3487552.3487845)). Putting these together gives a checklist, from cheap to expensive:

1. Histograms, compared against a real-vs-real noise floor.
2. Hit-rate curves across cache sizes.
3. Misses after pauses, by gap length.
4. Session shape: turns, fan-out, duration.
5. A few real server runs that compare the decision (the configuration chosen, the fleet size), not just the latency numbers.

## What's still missing

Some problems aren't solved by any tool yet, including our own inference-perf.

**Knobs are set by hand.** No tool we found fits a session generator to logs. Logs come in a ladder of richness: counts and timestamps ([Azure](https://github.com/Azure/AzurePublicDataset)), then a session id ([BurstGPT](https://github.com/HPMLL/BurstGPT)), then cached tokens ([Chutes](https://arxiv.org/abs/2608.13573), Copilot), then tokens per message segment (Copilot, FreeInference), then block hashes ([Mooncake](https://www.usenix.org/conference/fast25/presentation/qin), FreeInference). The richer the log, the less a generator has to guess. Without a session id, sessions can be rebuilt from token counts: the Chutes study links each request to the later one it "grew into", but didn't check this against ground truth. And the BLIS simulator removed its trace-to-statistics mode as "lossy". Fitting a generator from real traces, including metadata-only ones, is on our roadmap.

**Cross-session reuse is limited.** inference-perf shares a system head and per-theme prompts across sessions; other generators offer a shared prefix or a pool of prefixes at most. There's no knob yet for multi-tenant prefix-sharing patterns, such as many users of the same agent sharing its long tool definitions.

**Long sessions.** Real agent sessions last days. In [TraceLab](https://arxiv.org/abs/2606.30560), 1% run past 206 hours, and human pauses take 92% of the wall clock. In one day of production coding-agent traffic, the median session was executing for only 20% of its lifetime ([AgentSysBench](https://arxiv.org/abs/2608.15127), §7.1). Nobody wants to replay for days, so tools shorten sessions: speed-ups, gap caps, idle watchdogs, time limits or mid-session starts. Each of these changes the cache:

- Gap caps are the most common: inference-perf's replay caps each pause at `max_wait_ms` (15 seconds by default). But they remove exactly the pauses that would have emptied the cache.
- AIPerf's AgentX replay starts each session part-way through and first sends the earlier history to warm the cache. That warms the session's own prefix, but not the other traffic that real days would leave in the cache.
- The reason runs deep: whether a session's cache survives "depends on the number of competing requests in between rather than on elapsed time" ([CoRE/APP](https://arxiv.org/abs/2612.16206)). So any change to pauses or to concurrency changes what gets evicted.

None of the tools we surveyed keeps the cache realistic when it shortens pauses.

**The workload keeps changing.** A calibration ages with the agent version. In our own use of a coding agent, context windows grew from 200K to 1M tokens, and within weeks manual compaction disappeared once automatic compaction arrived. Over a longer span, the Chutes trace shows a year of workload change. And some agent tools regenerate session ids after inactivity, so one agent can look like several sessions ([FreeInference](https://arxiv.org/abs/2612.11778)). A generator can't be calibrated once and left alone: it has to be re-checked against fresh traces as agents change.

**Validation is still mostly histograms.** The next step is TRAGEN-style hit-rate curves and decision-level checks, as in the checklist above.

## When to use what

| Tool type | Good for |
|---|---|
| Learn from logs (Dynamo datagen, ServeGen) | load and capacity tests, where arrival rates and lengths matter but sessions don't |
| Transform a recording (AIPerf Synthesizer, XPerf) | running a trace you already have at higher load, or with different arrival patterns |
| Simple rule-based (GuideLLM, vLLM and SGLang multi-turn) | quick multi-turn and prefix-cache checks |
| AIPerf Agentic Code Gen | cache-structure tests without real content |
| BLIS | trying designs in a simulator, without GPUs |
| inference-perf | testing a feature on agent behavior that real traces don't contain, with realistic content and subagents |

Real traces remain the reference. Use them whenever they contain the behavior you're testing. When they don't, generate it, and check that everything else in the trace still looks real.

## Related reading

- **Validation-driven Deployment of LLM Inference Platforms for Agentic Workloads** ([arXiv 2611.25905](https://arxiv.org/abs/2611.25905)) describes the inference-perf generator, which procedurally builds agentic sessions with themes, tool loops, subagent fan-out and compaction, and checks how close workloads are to production.
- **[From agent traces to replay](https://llm-d.ai/blog/from-agent-traces-to-replay)** compares public agent-trace datasets and the ways to replay them. Fixing how requests were rendered raised prompt reuse from 59% to 96%, an effect metadata can never show.