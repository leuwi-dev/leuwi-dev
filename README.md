<div align="center">

# Leuwi

**Postgres-native distributed infrastructure in Rust**

Reliable building blocks for teams that want strong consistency and crash recovery without running extra clusters.

[leuwi.com](https://leuwi.com) · [The Pragmatic Backend](https://thepragmaticbackend.com) · [Maintainer](https://github.com/shellrean)

</div>

---

### Philosophy

- **Postgres first:** build on the database you already operate and back up.
- **Small, auditable surface:** transparent SQL schemas, minimal dependencies, low exit cost.
- **Honest failure modes:** MVCC bloat, locking trade-offs, and recovery paths documented openly.
- **No magic:** explicit state and predictable behavior over heavy abstractions.

### When NOT to use Leuwi

Leuwi targets pragmatic, moderate-scale workloads. Dedicated tooling is usually a better fit when:

- Sustained write volume causes MVCC bloat to outpace vacuuming. Use WAL/CDC instead (for example, Debezium or Redpanda Connect).
- You need global multi-region orchestration, massive workflow histories, or mature polyglot SDKs. Use Temporal or Restate.
- You only need a simple destructive job queue. Use a lightweight SQL queue such as PGMQ.

### Engineering Notes

Architecture deep-dives, failure scenarios, and trade-offs are published at **[The Pragmatic Backend](https://thepragmaticbackend.com)**.

---

<div align="center">

<sub>Maintained by <a href="https://github.com/shellrean">Kuswandi (shellrean)</a> · Built to stay simple.</sub>

</div>
