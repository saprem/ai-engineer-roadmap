# Coding Interviews

The goal isn't to grind 500 problems — it's to **recognize patterns** and communicate a correct,
tested solution under time pressure. For AI roles, expect either classic DS&A **or** a practical round
(build/debug a small LLM feature); prepare both.

## The patterns that cover most problems
- **Arrays / hashing** — frequency maps, two-sum family, prefix sums.
- **Two pointers / sliding window** — subarrays, strings, pairs.
- **Stack / monotonic stack** — spans, next-greater, parsing.
- **Binary search** — on arrays *and on the answer* (search space).
- **Linked lists** — fast/slow pointers, reversal.
- **Trees / BST** — DFS/BFS traversals, recursion, invariants.
- **Graphs** — BFS/DFS, topological sort, union-find, shortest path (Dijkstra/BFS).
- **Heaps / priority queues** — top-k, merge-k, scheduling.
- **Backtracking** — permutations, combinations, subsets, constraint search.
- **Dynamic programming** — 1D/2D, knapsack, intervals, strings; define the state first.
- **Intervals** — sort + sweep, merge, overlaps.
- **Greedy** — exchange argument; know when greedy is *wrong*.

> If you learn to map a new problem to one of these patterns, you've won most of the round.

## How to run a coding round (say your work)
1. **Clarify** inputs, outputs, constraints, and edge cases. Restate the problem.
2. **Examples** — walk a small example by hand; note edge cases (empty, dup, overflow, single).
3. **Approach first** — state a brute force, then the optimized idea, with **time/space complexity**,
   *before* coding. Get a nod.
4. **Code cleanly** — good names, small steps, narrate as you go.
5. **Test** — dry-run the example, then edge cases; fix bugs calmly.
6. **Complexity & improvements** — restate Big-O and what you'd do with more time.

## Study plan (fold into the [12-week plan](../plan/12-week-plan.md))
- 2–3 problems most days, **on a timer** (~25–35 min each), one pattern at a time.
- Redo problems you missed after a few days (spaced repetition) — log them in `mistakes.md`.
- Mix difficulty: mostly mediums, a few hards; simulate real rounds with mocks.
- **Pick one language** and know its standard library cold (collections, sort, heap, sets/maps).

## For AI-role practical rounds
- Build a small feature live: call an LLM, parse **structured output**, add retries/guardrails, maybe a
  tiny RAG or tool-call loop. Clean code, error handling, and a quick test matter more than cleverness.
- Debug a broken prompt/pipeline: inspect the actual prompt and output, isolate the failing step.
- See [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md) for the substance.

## Resources
LeetCode (patterns/company tags), NeetCode's roadmap, *Cracking the Coding Interview*, and mock
platforms (Pramp, interviewing.io) — verified links in [resources/README.md](../resources/README.md)
and teachers in [resources/youtube-and-teachers.md](../resources/youtube-and-teachers.md).
