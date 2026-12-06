# Evidence ledger

### Subject and evidence standard

Inspected the fork's assessment-v1 tip at `de4b2e4193cb5a2de921d7a356d6e52d4c918706`. The initial clean checkout was main, which lacks the V1 goals. Local and live remote assessment-v1 SHAs agreed before switching. Used docs/GOALS.md:11–40 and the closing release rules as authority. Read the two earlier assessments, README, CONTRIBUTING, docs/architecture.md, docs/orchestrator.md, ADRs 0001–0005, pyproject, Makefile, CI and repository package/test layout. No repository AGENTS.md or GLOSSARY.md was found. GOALS excludes service infrastructure and future Verify mode from V1.

Runtime-verified means observed on this workload. Source-verified means traced to the pinned implementation. A failed acceptance guarantee can follow from a source contradiction even where the benign demo passes. Inferences about other workloads are labeled in the performance assessment. A missing human record is an open gate.

### Applied skills and coverage

All three requested skills were installed under the task user's .agents/skills directory. **karpathy-guidelines** informed explicit assumptions, scope discipline, positive counterexamples and falsifiable closure conditions. **improve-codebase-architecture** informed the investigation of friction across acceptance and recovery and the evaluation of preserving each existing decision. **codebase-design** informed the deletion test, real versus hypothetical adapter seams, locality and use of public interfaces as test surfaces. For example, deleting the model protocol would push provider translation into four roles, while deleting a forwarding read wrapper would move little policy. Applied the **Cloud Environment runtime** skill for branch, networking, installation and Docker checks. No requested skill was unavailable. The requested Markdown assessment took precedence over the architecture skill's interactive HTML, grilling and implementation workflows.

Read-only independent reviewers investigated orchestration, agent policy, sandboxing and context. Their findings were checked against source and actual artifacts. Other assigned reviews returned no substantive evidence, so requirements and alternatives were checked directly. Coverage included CLI/settings, all four roles and prompts, shared dispatch, budgeting, model translation and retries, code index/parser/SQLite/skeleton, artifacts, Git, setup, Docker, telemetry, tests and CI. The [module review](CODE_QUALITY_ASSESSMENT.md) and [requirements matrix](V1_READINESS_ASSESSMENT.md) record that checklist.

### Executed checks

Commands below omit only temporary-directory names, logging destinations and environment-specific interpreter paths. Provider credentials were inherited through the configured client and are absent from the evidence. Diagnostic runners were kept outside the repository.

| Command family | Result and scope |
|---|---|
| git rev-parse, status, ls-remote --heads origin refs/heads/assessment-v1 | Established precise revision, clean initial tree and designated fork. |
| uv sync --locked --group dev, uv build --wheel, uv venv, uv pip install --python <clean interpreter> <wheel>, python -m oswald.cli --help | Locked dev install with Python 3.12.14. Fresh wheel install exercised module help outside checkout. All four Markdown prompts packaged. Full live workflow used the locked environment. |
| ruff check ., ruff format --check ., mypy src tests, lint-imports | Clean, 120 formatted files, 102 typechecked source files and six import contracts kept. |
| pytest --basetemp=<temporary> -q -p no:cacheprovider | All 499 passed, including Docker cases. Branch-enabled combined coverage 87%. Bundled LiteLLM cost data, no scheduling workaround. Existing clarification harness supplied “Set value strictly to 42”. |
| docker --host=unix:///var/run/docker.sock info, module CLI with python:3.12-slim | Managed Docker 29.9.2. The suite exercised mount, command execution, default network isolation and lifecycle. Enforced CPU/memory/PID ceilings remain an independent release-host gate. |
| git clone --local, git apply --check, git apply, python -B -m unittest discover -v | Independently replayed the live text patch on a fresh base. The first manual container bind could not read the diagnostic checkout permissions. Passing the three synthetic Python files on stdin into an offline read-only container with a temporary filesystem allowed the replay to complete, two tests passed. |
| WorktreeManager.create_worktree/get_diff/remove_worktree, git apply --check | Added a three-byte binary file in an isolated worktree. Captured a binary difference marker only. Clean-base replay exited 1 (F10). |
| Two python -m oswald.cli processes using --plan, one base repo, distinct --output directories | Both returned STOPPED for the saved question with distinct IDs and empty cleanup errors. Only the original base worktree remained. Both stopped before Docker or inference. |

[Check results](evidence/test-results/checks.txt) · [Scenarios](evidence/runtime-traces/scenarios.json) · [Binary result](evidence/reproductions/binary-roundtrip.txt)

### Live model and execution evidence

Used the environment's configured NVIDIA NIM model `nvidia/nemotron-3.5-super-vl-120b-a12b` and restricted the diagnostic hook to the configured NVIDIA endpoint. NVIDIA documents free prototyping access. The spending assumption was zero incremental dollars on that access, with no paid fallback. Account billing statements were unavailable. A separate harness capped admissions at 24 across live scenarios, 1,536 output tokens per dispatch, and 360,000 cumulative reservation units. Each reservation counted serialized ASCII request-message/tool bytes plus maximum output and 512 units for framing. This deliberately conservative approximation is not a provider tokenizer or verified invoice. The harness refused further dispatch at its limits independently of Oswald. Adapter retries were disabled. The successful task also had a 55,000 reported-token threshold, per-request deadline of 65 seconds, stage timeout of 150 seconds and role ceilings of 4/6/7/3. Only synthetic repository contents and task material were used. [NVIDIA NIM](https://developer.nvidia.com/nim)

The live ambiguity case used one Planner turn and a 15,000-token application threshold. It stopped with “Which integer should value() return?” A separate CLI invocation supplied the predetermined answer “Return exactly 2. Preserve existing tests. Verify with unittest.” Planning resumed and execution reached Tester, where the external 24-request allowance refused another call. That terminal failure was intentional and cannot establish a product defect. Across both tasks, 24 admitted calls reported 53,620 input and 7,691 output tokens against 242,212 reservation units. No provider invoice was available. The JSONL alternates admitted request and response records, with the first 19 pairs belonging to the successful run.

The harness called the actual CLI main function, original adapter and real Docker runtime. It wrapped LiteLLM's async completion entry solely to enforce the request allowance, reduce the response cap and record whitelisted metadata. No model replies were injected for the live success. It took 19 completions (4/6/7/2), 23 tool calls and one implementation attempt. Provider-reported totals were 46,964 input and 4,792 output tokens. No pricing inference was derived from the app's default zero price.

Planner listed and read files, then proposed a correct behavioral goal and an invalid file target. Coder changed one return value and reported optional static checkers unavailable. Tester wrote an exact-value test, preserved the baseline and obtained two passing unittest cases. A repeat command reused evidence on the unchanged fixture. Reviewer read source and approved the cumulative change. A separate scripted Docker run deliberately produced 3 instead of 2, recorded one failed unittest and CHANGES_REQUESTED, then reran the chain and recorded one pass and APPROVED. Its model judgment is scripted, its test exits are real. No claim of independent discovery by the live model follows from that fixture.

[Live request and response metadata](evidence/runtime-traces/model-calls.jsonl) · [Selected handoffs](evidence/sample-artifacts/handoffs.json) · [Resulting patch](evidence/sample-artifacts/live.patch)

### Reconciliation with earlier assessments

| Earlier claim | Check at this commit |
|---|---|
| Real flow was unverified beyond scripted local execution. | Superseded for the one NVIDIA/unittest case and the scripted Docker cases. Broader provider, environment and repository compatibility remains open. |
| Counts and latest tests can overstate evidence, role controls do not establish final scope. | Confirmed F01–F04. Runtime success and the review's actual cumulative diff are positive counterexamples to any claim the agents never execute or inspect tests. |
| Setup is best effort and container networking is distinct from model data transmission. | Confirmed F05/F15 and private review. Offline Docker worked on the trusted fixture. |
| Local recovery is stage-based and patch transport may be incomplete. | Confirmed F06, F08–F10. Text replay succeeded and binary replay failed. |
| CLI has no real budget guard and gives Coder/Tester 100 turns. | Superseded. CLI shares TokenAndCostBudgetGuard, with default role ceilings 15/25/35/10. Optional token/price settings exist. Lifetime spend still lacks a hard guarantee (F07). |
| Deadlines, rejection and setup guidance drift. | Configured default provider deadline is 90 seconds, while guide still says 300. First rejection can trigger correction. Setup can attempt installation. See F05/F14. |
| Reviewer and observability scope. | Read-only tools can be supplied to Reviewer. Structured progress and optional OTel exist. No mandatory service is needed. A service roadmap and a quantitative market thesis supply no V1 acceptance evidence. |

An isolated setup helper check also returned normally after every simulated prerequisite command failed. [F05 setup result](evidence/reproductions/setup-result.txt)

Context7 resolved the official /github/spec-kit documentation and returned its spec-driven.md specification, plan and tasks workflow. The closest public alternatives were checked directly against their official repositories. Ralph describes plan/build/verify/fix, Spec Kit specifies plan/tasks, and gstack illustrates review and QA. This verifies documented capabilities only. Popularity, quality improvements and product-market fit were not inferred. Performance formulas assume one fresh CLI invocation, configured role loops, a fixed eligible file set for a scan and default schema retry policy. There was no benchmark, profiling, load testing or empirical competitive comparison. [Ralph](https://github.com/Ralph-Workflow/Ralph-Workflow) · [Spec Kit](https://github.com/github/spec-kit) · [gstack](https://github.com/garrytan/gstack)
