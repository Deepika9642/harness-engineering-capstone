# Reflection Brief – Harness Engineering Capstone
 
**Name:** Deepika
 
**Date:** 2026-12-29
 
## Environment
 
- **Model(s):** Claude Haiku 5.5
- **OS/Python:** Linux / Python 3.13
- **Approx. API spend:** System 1 run estimated at $0.0207. Total spend across all systems was not recorded.
 
## Part 1 – Per-system
 
### System 1 – Agentic Loop
 
**1. Loop control**
 
The `run()` function in `claims_intake/loop.py` controls termination using `response.stop_reason`. It executes tools and continues when the reason is `tool_use`, returns the final state on `end_turn`, and raises `UnexpectedStopReason` for any unexpected value. The `Budget` provides a safety limit without silently truncating the loop.
 
**2. Anti-pattern**
 
The `tests/test_antipatterns.py` file checks that the loop does not use an integer-literal iteration cap as its primary stopping mechanism. A fixed iteration limit could stop the agent before it completes required tool calls and produces its final response. Instead, `run()` uses `response.stop_reason` for loop control and a configurable `Budget` as a safety mechanism. Evidence: System 1 test run, 30 passed.
 
**3. Tool design**
 
In `claims_intake/tools.py`, `classify_claim` determines the claim category, while `assess_severity` evaluates damage or injury severity. Their descriptions help the agent select the correct tool even when the inputs overlap. Structured errors containing `error_category` and `is_retryable` allow the agent to distinguish temporary failures from permanent ones instead of treating every error as an ordinary message.
 
**4. Your numbers**
 
The kitchen fire claim `claim_01_kitchen_fire` completed in 4 turns at an estimated cost of $0.0025 and was routed successfully. The overall run processed 8 fixtures at an estimated cost of $0.0207. Results can differ from the README sample because model responses and tool interactions can vary. Evidence: `system1/summary.md`, run ID `20261229_142539`, and `system1/trace.jsonl`.
 
### System 2 – Context Strategy
 
**5. The reduction**
 
The baseline was 52,347 tokens and the assembled context was 22,843 tokens, giving a 56.36% reduction. The active conversation section dominated with 21,374 tokens. I kept it verbatim because it contains current customer requests, dates, payment constraints, and multiple details where exact wording matters. Evidence: `system2/budget.json` and `system2/context.md`.
 
**6. Summarize versus preserve**
 
The section counts were: case facts 270 tokens, resolved refund 664, resolved subscription 556, and active conversation 21,374. Stable case facts and resolved history can be summarized because they are already settled. Active requests should be preserved verbatim to avoid losing exact dates, payment details, and customer instructions. Evidence: `system2/budget.json`.
 
**7. Facts block**
 
The normal evaluation in `system2/eval.jsonl` passed all 6 questions. In `system2/eval_control.jsonl`, Q6 failed after the facts block was removed because the exact structured status token `in_progress` was unavailable. This shows that important structured facts must remain accessible even when other context is compressed. Evidence: both evaluation files in `system2/`.
 
### System 3 – Claude Code Configuration
 
**8. Path-scoped rules**
 
The frontmatter in `system3/.claude/rules/tests.md` uses the patterns `**/*.test.tsx` and `**/*.test.ts`. These patterns apply test conventions to matching files throughout the repository. This is better than placing test-only conventions in a directory-level `CLAUDE.md`, because the rules can cover test files across different folders. Evidence: `system3/.claude/rules/tests.md`.
 
**9. Forked skill**
 
In `system3/.claude/skills/deploy-check/SKILL.md`, the configuration contains `context: fork` and an `allowed-tools` list. The fork keeps the skill's work isolated, while the read-only tool allowlist prevents it from changing files or performing deployment actions. Without these restrictions, a review task could have a wider impact on the repository. Evidence: `system3/.claude/skills/deploy-check/SKILL.md`.
 
**10. Scope validator**
 
The project-level `CLAUDE.md` and `.claude/standards/testing.md` contain shared repository conventions that teammates can use. User-level files such as `~/.claude/commands/` contain personal commands and preferences that are not shared through the repository. The validator output was `OK`. Evidence: `system3/CLAUDE.md` and `system3/validator_output.txt`.
 
### System 4 – Shift Monitoring and Orchestration
 
**11. Push work down**
 
The warm tier stores defects in SQLite and creates indexes on `(shift, ts)` and `ts`. The `defects_since()` query filters by timestamp, sorts newest first, and applies a row limit in SQL. This avoids loading the full defect history into memory. Evidence: `shift_monitor/warm.py`, especially `SCHEMA_SQL` and `defects_since()`.
 
**12. Crash recovery**
 
In `shift_monitor/recovery.py`, the stale-resume threshold is 30 minutes. An incomplete recent run can resume, while an empty, completed, or stale run starts fresh. A fresh run avoids continuing from outdated partial state and can use a summary to retain important previous findings. Evidence: `shift_monitor/recovery.py`.
 
**13. Small state**
 
The recorded hot-state size was 965 bytes. Keeping hot state small prevents the current shift context from growing without limit. Older defect records remain in the SQLite warm tier, which contained 40 defects; 17 were selected and 23 remained. Evidence: `system4/hot_state_size.txt` and `system4/defect_count.txt`.
 
## Part 2 – Synthesis
 
**14. Three layers**
 
- **Model:** Claude Haiku 5.5, recorded in `system1/summary.md`.
- **Harness:** `claims_intake/loop.py`, which manages tool execution and controls the loop using `stop_reason`.
- **Orchestration:** `shift_monitor/recovery.py` and the shift-monitor pipeline, which coordinate recovery and state across shifts.
 
These layers work together: the model reasons, the harness controls execution, and orchestration manages work across runs.
 
**15. Deterministic versus prompt**
 
The 30-minute recovery threshold in `shift_monitor/recovery.py` is deterministic because code enforces the exact rule. Claim classification and tool selection in System 1 depend more on model reasoning and instructions. I would use code for safety-critical limits and predictable decisions, and prompts for tasks that need flexible interpretation. Evidence: `shift_monitor/recovery.py` and `claims_intake/tools.py`.
 
**16. Context management**
 
System 2 reduced context from 52,347 to 22,843 tokens, a 56.36% reduction within a session. System 4 maintained a 965-byte hot state and stored 40 defects in the warm database, selecting 17 for processing. Both systems keep relevant information available without carrying unnecessary history. System 2 uses summarization, while System 4 uses separate hot and warm storage tiers. Evidence: `system2/budget.json`, `system4/hot_state_size.txt`, and `system4/defect_count.txt`.
 
**17. Reliability you cannot see in one run**
 
A successful run alone does not prove that an agent handles unexpected conditions correctly. System 1's anti-pattern tests verify that unexpected stop reasons are handled rather than silently accepted. The System 1 test suite passed 30 tests. These checks matter before shipping because they catch failures that may not appear in a normal run. Evidence: `system1` test results and `tests/test_antipatterns.py`.
 
**18. Blast radius**
 
The System 3 deploy-check skill is a useful example. If it behaves incorrectly, it could affect the deployment review process, but its read-only allowed-tools list limits what it can change. Its enforcement point is `system3/.claude/skills/deploy-check/SKILL.md`. A simple kill switch is to stop invoking or disable the skill until it has been reviewed. Evidence: the skill file and `system3/validator_output.txt`.
 
**19. What broke**
 
One environment issue was locating hidden Claude Code configuration files and using the correct project directory. I checked the working directory with `pwd` and used `ls -la` to reveal hidden folders. I then checked the configuration and ran the validator successfully, which returned `OK`. Evidence: `system3/` configuration files and `system3/validator_output.txt`.
 
**20. What I would change**
 
I would add centralized observability for tool errors, retries, token usage, and recovery decisions across all four systems. System 2 showed that removing a critical facts block caused Q6 to fail, while System 4 showed the importance of bounded state and recovery rules. A shared monitoring approach would make these issues easier to detect and investigate before deployment. Evidence: `system2/eval_control.jsonl`, `system2/budget.json`, and `system4/hot_state_size.txt`.

**Fork isolation**
 
In `shift_monitor/fork.py`, `fork_for_hypothesis()` creates a separate directory for each hypothesis and copies the baseline hot state into that directory as `hot_state.json`. Each investigation uses its own copied state and separate scratchpad, leaving the main hot-state file unchanged. After the investigations, `merge_findings()` reads the separate scratchpad files and appends their findings to the main scratchpad. This prevents one hypothesis from contaminating another or modifying the shared baseline. Evidence: `shift_monitor/fork.py`.
 
