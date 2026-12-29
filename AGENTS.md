# Contributor guidance

Follow [CONTRIBUTING.md](CONTRIBUTING.md), the [README](README.md), and the
[shopping capability specification](docs/capability-specification.md). The linked DDD pilot is
advisory; existing checks and approvals still apply.

Before implementing an observable behavior change, propose the spec delta and concrete positive
and negative acceptance examples; seek the owner decision for ambiguity. Verify the examples and
update the spec and affected documentation in the same PR. Record evidence, gaps, affected
cross-repository owners and exact version or revision pins. For no observable change, explain why
and identify regression evidence. Do not treat tests or observed code as owner approval.
