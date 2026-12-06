# Oswald V1 technical assessment

**Release decision: no-go. Retain the local four-role architecture.** At commit `de4b2e4193cb5a2de921d7a356d6e52d4c918706` the configured NVIDIA model completed a task through Planner, Coder, Tester and Reviewer. Its patch applied cleanly to the base commit and both unittest cases passed on independent replay. The same run illustrates why a successful demonstration is insufficient for release. Its plan listed a fictitious edit target, and its review artifact contained a test change absent from its structured list of modified files. [Handoffs](evidence/sample-artifacts/handoffs.json) · [Patch](evidence/sample-artifacts/live.patch)

The strongest engineering decisions are the pinned Git worktree, injectable model and sandbox interfaces, fresh role contexts and inspectable artifacts. The central weakness is the absence of one authoritative relationship among authorized scope, tested candidate, review and delivered patch. Existing tests can change during verification. A later edit can outlive a green test result. The report can therefore imply more than the evidence supports. These are release blockers even for a trusted local user. [F01–F04](TECHNICAL_FINDINGS.md)

The local CLI is a credible foundation for continued V1 development. Maintaining the acceptance and recovery paths is materially harder than extending the provider or parser adapters. A failed setup, interrupted task or resumed budget can cross several ownership boundaries. A three-byte binary fixture also produced a patch Git could not apply. A rewrite or distributed service would leave those problems intact. [Architecture](ARCHITECTURE_ASSESSMENT.md) · [Engineering quality](CODE_QUALITY_ASSESSMENT.md)

Independent execution and correction could improve output quality where requirements have a trustworthy executable oracle. Structured records could save review time if developers can identify exactly what passed and what remains unknown. Four serial roles also repeat context, spend and provider waits. Comparable workflows exist. Relative accuracy, cost, latency and human effort remain unmeasured. [Performance potential](PERFORMANCE_POTENTIAL.md)

### Evidence and unresolved decisions

The assessment combined source and ADR inspection, independent subsystem reviews, a clean wheel install, project quality checks, 499 passing tests, real NVIDIA/Docker execution and bounded functional probes. Rootless CPU, memory and PID enforcement remains unverified on a compatible release host. Concurrency evidence covers a narrow pair of separate planning processes. No stakeholder sign-off or discovery record was available. [Methods and limitations](EVIDENCE.md)

The team and mentor should decide who may change trusted tests, authorize scope extensions, admit unknown evidence or renew spending, and which hosts, patch types and concurrency cases V1 supports. A proposal to concentrate these policies in local task and verification modules remains subject to review. [Requirements and gates](V1_READINESS_ASSESSMENT.md)

### Artifact manifest

| Document or sample | Purpose |
|---|---|
| [Architecture](ARCHITECTURE_ASSESSMENT.md) | Executable workflow, invariants, alternatives and trade-offs |
| [Code quality](CODE_QUALITY_ASSESSMENT.md) | Source, tests, packaging and maintenance costs by module |
| [Findings](TECHNICAL_FINDINGS.md) | Canonical public register, severity, source, impact and closure criteria |
| [Performance potential](PERFORMANCE_POTENTIAL.md) | Conditional bounds and competing explanations |
| [Readiness](V1_READINESS_ASSESSMENT.md) | GOALS traceability and release decision |
| [Evidence](EVIDENCE.md) | Methods, skills, commands, source checks and limitations |
| [Quality checks](evidence/test-results/checks.txt) | Sanitized command results |
| [Model calls](evidence/runtime-traces/model-calls.jsonl) | Allowlisted request/response metadata in dispatch order |
| [Scenarios](evidence/runtime-traces/scenarios.json) | Outcomes by fixture and adapter |
| [Handoffs](evidence/sample-artifacts/handoffs.json) · [live patch](evidence/sample-artifacts/live.patch) | Selected fields of real structured artifacts and complete synthetic text patch |
| [Setup failure](evidence/reproductions/setup-result.txt) | Failed prerequisite commands in an isolated helper check |
| [Binary replay](evidence/reproductions/binary-roundtrip.txt) | Independent patch transport check |

A confidential defensive review is held separately from this public handoff.
