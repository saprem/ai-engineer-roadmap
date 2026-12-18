# Distributed Systems

The theory under system design. Senior/Lead interviews reward engineers who can reason about
**consistency, failure, and coordination** precisely — not just name databases. Pair this with
[system-design/README.md](../system-design/README.md) (the application) and
[troubleshooting/README.md](../troubleshooting/README.md) (the failure modes in practice).

> Core truth: in a distributed system, **the network is unreliable, nodes fail independently, and there
> is no global clock.** Every hard concept below is a consequence of those three facts.

## The fundamentals
- **CAP & PACELC** — under a **P**artition, choose **C** or **A**; **E**lse (normal operation) trade
  **L**atency vs **C**onsistency. Real systems are *tunable*, not purely CP/AP. Say this precisely.
- **Consistency models** — linearizable/strong → sequential → causal → read-your-writes → monotonic →
  **eventual**. Pick per use case (payments vs like-counts). Know what each buys and costs.
- **Time & ordering** — no global clock; **logical clocks** (Lamport), **vector clocks**, and why "last
  write wins" silently loses data. Hybrid logical clocks in modern DBs.
- **Replication** — single-leader (most common), multi-leader, leaderless (Dynamo-style quorums,
  `R + W > N`); sync vs async; **replication lag** and read-your-writes consistency.
- **Partitioning/sharding** — by hash / range / directory; **consistent hashing** + virtual nodes;
  rebalancing; **hot shards** and how to avoid/fix them.
- **Consensus** — **Raft** (understandable) and Paxos; leader election; replicated logs; quorums. Used
  by etcd/ZooKeeper/Consul for coordination. Know *when you actually need consensus* (and when you don't).
- **Transactions** — ACID; isolation levels (read committed → snapshot → serializable) and the anomalies
  each prevents; **2PC** and its blocking failure mode; **sagas** for long-running/cross-service work.
- **Idempotency & exactly-once** — "exactly-once delivery" is effectively a myth; you engineer
  **at-least-once + idempotency** (dedup keys, idempotency tokens) to get exactly-once *effects*.
- **Messaging** — logs (Kafka) vs queues (SQS/RabbitMQ); ordering, partitions, consumer groups,
  backpressure, DLQs, and delivery guarantees.

## Failure modes to name on sight
Partial failure & gray failures; network partitions; cascading failures & retry storms (→ backoff +
jitter, circuit breakers, load shedding); thundering herd / cache stampede; clock skew; split-brain
(→ quorum/fencing); slow node dragging down the system (→ timeouts, hedged requests, bulkheads); data
loss from async replication on failover. For each, be ready with the **standard mitigation**.

## How to study
- **Read:** *Designing Data-Intensive Applications* (Kleppmann) — the canonical text; Chapters 5–9 are
  the heart (replication, partitioning, transactions, consistency, consensus).
- **Watch/skim:** the Raft visualization; MIT 6.824 distributed systems lectures (public).
- **Build:** a small replicated key-value store with a leader + followers; inject a partition and reason
  about what the clients see. Then add quorum reads/writes.
- **Connect to practice:** every concept here shows up in
  [system-design questions](../interview-prep/system-design-questions.md) — do reps.

Verified links (DDIA, MIT 6.824, Raft, Jepsen analyses, papers) live in
[resources/README.md](../resources/README.md).
