# atto-vector-db.atto

Mutable vector indexes, similarity queries, filtering, persistence and snapshots.

## Proof of concept

Compare search results to a brute-force reference after inserts and deletes.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Index seeded vectors and compare top-k results with exhaustive search.

### Architecture
- vector store
- exact search oracle
- ANN index
- metadata filter

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Exact oracle agrees; ANN recall and latency measured separately.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Vector store, exact search oracle, index builder, filter evaluator. Use explicit state owners and bounded typed messages.

### Algorithm and implementation order
Implement fixed dimension finite vectors and exact squared L2/cosine with deterministic tie ordering; add HNSW only after oracle, immutable index generations and bounded query budgets.

### Executable acceptance workload
10k seeded vectors, compare top-k with exact oracle, test zero vector, NaN, deleted item and index rebuild.

### Formal obligations
Exact ranking equivalence for baseline; approximate recall measured not proven; no stale deleted ID after committed generation. Document assumptions, model bounds and counterexamples; model evidence does not certify guest execution.

### Benchmark
Recall@k, p99 search, build/update cost and memory. Pin workload, compiler/source SHAs, environment and actual runner; record raw measurements.

### Delivery gates
- Deterministic Atto fixture with independent oracle and negative tests.
- Real guest integration and bounded-resource/failure tests, when authorized.
- Formal checks and applicable backend parity; AOT/zero-guest-GC require measured evidence. Host-only and zero-step CI are not guest evidence.
<!-- /atto-poc-implementation-v2 -->
