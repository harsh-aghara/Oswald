# Oswald Goals, V1 Requirements, and Roadmap

## End goal

Build a model-agnostic software engineering tool that turns requirements into independently tested and reviewed changes, and verifies changes produced by other coding tools. Keep developers in control of acceptance.

**Engineering principle:** build for current requirements, preserve clean boundaries, and add complexity only when justified. Never compromise correctness or verification to ship faster.

Version numbers below are roadmap milestones, not semantic-version tags. Differentiation describes intended advantages to demonstrate, not established superiority.

## V1 — Reliable CLI

**Goal:** Deliver a usable implementation of the mentor's four-agent framework and demonstrate it on real repositories.

### Required features

- [ ] Installable CLI with simple setup, model configuration and documentation.
- [ ] Interactive execution: submit a task, select repository/base ref, inspect plan, answer clarification questions, resume, cancel and inspect results.
- [ ] Headless execution: equivalent single-task workflow, machine-readable output and explicit exit outcomes; stop rather than prompt when input is needed.
- [ ] Develop mode: Planner → Coder → Tester → Reviewer, with isolated contexts, role-specific permissions and models, structured handoffs and bounded correction.
- [ ] Per-task Git worktree, sandbox, unique task ID, persistent artifacts, logs and stage continuation.
- [ ] Readable final report: patch, acceptance criteria, actual test results, review findings and unverified behavior. Human-controlled patch acceptance; no automatic push, merge or deployment.
- [ ] Harden exact-change test evidence, trusted test integrity, final diff scope, sandbox/setup failure handling, cancellation, recovery, state writes and cost/time/retry limits.
- [ ] Validate real model and Docker execution. Start with documented Python/pytest or unittest repositories.
- [ ] Test concurrent independent CLI processes, including same-repository worktrees, cleanup and artifact isolation. Support only the concurrency scenarios that pass; document restrictions and aggregate resource limits.
- [ ] Provide a reproducible demo, quickstart and troubleshooting guide.

**Parallelism:** one task per CLI instance; separate terminal sessions may run concurrently after validation. No single-session task manager.

**Not in V1:** standalone verification or individual-agent modes, GitHub/Slack integrations, web UI, background daemon, Redis, external queue, PostgreSQL or mandatory API service.

**Differentiation goal:** a controlled requirement-to-patch workflow with inspectable evidence, enforced role separation and explicit human acceptance—not merely four agents or a chat interface.

### Gate to V2

- [ ] Clean installation and successful real model/Docker runs in supported environments.
- [ ] Demonstrate three cases to the mentor: successful change; ambiguity stopped and resolved; defective implementation caught and corrected or blocked.
- [ ] Regression checks cover stale evidence, scope/permission violations, setup errors, cancellation, recovery and bounded spending/rework. No unresolved critical failures within pilot scope.
- [ ] Separate-process concurrency behavior is tested and documented.
- [ ] Team and mentor review the baseline and agree on the verification experiment. Begin developer discovery during V1.

## V2 — Independent verification

**Goal:** Let users keep their preferred coding tools while using Oswald to independently verify changes.

### Required features

- [ ] Verify mode: Tester → Reviewer, accepting a base commit and candidate patch/commit, requirements, acceptance criteria and authorized checks.
- [ ] No production code modification in Verify mode by default. Preserve trusted tests; isolate and disclose any generated tests.
- [ ] Bind verification evidence to the exact candidate and environment. Report passed, failed and inconclusive checks separately from model judgment.
- [ ] Return actionable findings and proposed corrections to the user or their chosen coding tool. Stop or report uncertainty when requirements/evidence are insufficient.
- [ ] Retain Develop mode, interactive/headless CLI, local persistence and existing safety gates.
- [ ] Compare both workflows against existing agents, structured competitor workflows and deterministic CI checks.

### Conditional features (only if users demonstrate need)

- [ ] Single-session multi-task manager: submit tasks across repositories/modes, list/switch tasks, clarify, resume and cancel independently. A waiting task must not block others. Use local asyncio scheduling, bounded concurrency, isolated worktrees and shared resource/provider limits. Test independent failure and cancellation.
- [ ] Plan-only, Implement-only, Test-only or Review-only modes with appropriate input contracts. Partial workflows must never imply full verification. Implement-only requires an approved specification.

**Not in V2:** mandatory service, Redis, distributed workers, web dashboard or GitHub/Slack integration. No daemon unless terminal-independent execution becomes a demonstrated requirement.

**Differentiation goal:** agent-independent, exact-change verification that reduces review effort or catches material defects beyond the user's existing agent and CI workflow.

### Gate to V3

Use the [proposed validation targets from the product and market assessment](PRODUCT_MARKET_ASSESSMENT.md#9-validation-plan-and-final-decision-rules) and agree on them before testing.

- [ ] Interview 12–15 developers: at least six demonstrate recurring verification friction and four agree to real-repository trials.
- [ ] Benchmark 20–30 tasks across 3–5 Python repositories, using independent acceptance checks and comparable budgets. Include existing agent + CI/review, structured alternatives, full Oswald, Verify mode and simple deterministic checks.
- [ ] Zero critical false passes on predefined negative fixtures; no materially worse acceptance quality; at least 20% reduction in median active review/coordination time OR confirmed material defect escapes (against a nonzero baseline), within agreed cost/latency limits.
- [ ] Five pilot partners: four complete a useful first run, three independently return on separate days and use Oswald on at least three real tasks, and two request continued use or integration.
- [ ] Confirm demand for GitHub/CI integration. If Verify wins, prioritize it; if Develop wins, retain it as primary. If neither adds measurable value, narrow or stop expansion rather than advancing automatically.

## V3 — GitHub-native workflow

**Goal:** Bring validated Oswald workflows into the developer's existing issue and PR process.

### Required features

- [ ] GitHub Actions integration using the headless CLI and GitHub's scheduling infrastructure.
- [ ] Authorized invocation through issue/PR mentions or commands, with status, findings, clarification replies and resumable execution across invocations.
- [ ] Verification reports/checks bound to the exact PR head commit; handle stale commits, duplicate events and cancellation.
- [ ] Expose Develop and/or Verify according to V2 results. Draft PR creation only if justified and explicitly authorized.
- [ ] Preserve branch protection, restricted permissions, credential safety and human approval. Treat issue text and fork code as untrusted. No automatic merge or deployment.

**Not in V3:** mandatory Redis, dedicated backend or web dashboard. Slack, Jira and Linear remain deferred.

**Differentiation goal:** consistent verification evidence and controlled development inside existing GitHub workflows, without requiring users to switch coding agents or adopt a separate hosted platform.

### Gate to V4

- [ ] Demonstrate reliable repeated use on real opt-in repositories, including clarification/resumption, exact-head reporting and rejection of unauthorized actions.
- [ ] Establish a concrete requirement that local CLI and GitHub Actions cannot satisfy economically, such as centralized scheduling, shared history/policy or multi-user/multi-machine execution.

## V4 — Shared service (conditional)

**Goal:** Support shared or distributed execution only when validated usage requires it.

### Features to introduce only as justified

- [ ] API, persistent transactional state, authenticated approvals and background workers.
- [ ] Durable queue and centralized scheduling if local scheduling is insufficient; evaluate Redis/Taskiq and PostgreSQL rather than mandating them.
- [ ] Web dashboard for shared task management, run history and policy.
- [ ] Slack/Jira/Linear or IDE integrations, broader language/OS support and enterprise features only for demonstrated needs.
- [ ] Measured concurrency limits, isolation, secrets handling, retention, auditability, cancellation, idempotency and recovery.

**Differentiation goal:** consistent acceptance policies and inspectable evidence across teams, repositories and coding agents, supported by demonstrated reliability.

**Completion gate:** meet agreed workload, security and recovery tests and demonstrate retained users who need the service. No mandatory cloud launch.

## Release rules

- Every version retains applicable correctness, safety and human-control guarantees.
- Keep Git worktrees, local artifacts and the existing orchestrator; avoid wholesale rewrites and speculative infrastructure. SQLite is an option if local persistence needs it.
- Optional features do not block release. Do not skip release gates just because the implementation is complete.
- Publish reproducible examples, honest comparisons and limitations. Prioritize actual adoption and repeat usage over GitHub stars alone.
