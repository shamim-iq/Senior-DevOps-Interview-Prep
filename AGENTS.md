# Interview preparation workflow

## Hard rule: push only when asked

- Only push when the user explicitly asks for a push. Completing a question, recording progress, committing, or resuming a session does not authorize a push.
- This rule supersedes earlier automatic-push instructions. A previous push request does not authorize future pushes.
- Keep changes local until a push is requested, and report their local/unpushed status accurately. Fetching and safe pull/rebase synchronization remain part of the session workflow.

## Repository layout

- This checkout corresponds to the local `interviews/` directory. Keep `README.md`, `Phase 1/`, and future `Phase 2/`, `Phase 3/`, etc. directly at its root; do not nest another `interviews/` directory.
- Expected origin: `https://github.com/shamim-iq/Senior-DevOps-Interview-Prep.git`. Primary branch: `main`.
- Preserve existing topic folders, questions, answers, scores, feedback, and progress.

## Before resuming preparation

1. Run `git status`, `git branch --show-current`, and `git remote -v`. Verify the checkout root, branch, origin, and local changes. Do not blindly replace an unexpected remote or rename an existing branch.
2. Always run `git fetch origin`. After fetching, inspect `git status --short --branch` and `git log --oneline --left-right HEAD...origin/main` to determine ahead/behind state.
3. Inspect any local changes, including untracked files. Commit valid local work or safely stash it (including untracked files when needed) before synchronization. Do not overwrite work. Restore any stash after synchronization, verify its contents, and retain it until restoration is confirmed.
4. When safe, synchronize the local `main` branch with `git pull --rebase origin main`. If on another branch, inspect its work before safely returning to main. If synchronization fails, report the blocker rather than continuing from potentially stale progress.
5. If conflicts occur, pause normal preparation, inspect every conflicting file, and reconcile both systems' progress logically. Never blindly choose one side. Preserve distinct attempts and historical scores; resolve numbering collisions without deleting either question. Ask for clarification if the records cannot be reconciled reliably. Continue the rebase only after checking the resolution.
6. Review Markdown throughout every `Phase */` directory, including topic-level `Feedback.md`, `Progress.md`, and `questions/*.md`. These synchronized files are the source of truth.
7. Reconstruct the current phase, started topics, completed questions, latest question number, pending question, actual average scores, strengths, weaknesses, retest areas, and readiness. Unassessed metrics remain N/A. If summaries disagree with question records, inspect and reconcile the discrepancy without inventing results.
8. Resume a pending question or choose the next sequential question from the synchronized history. Do not restart at Q01 if previous progress exists. Adapt difficulty and topics to actual performance and check for duplicates before asking.

Never use `git reset --hard`, `git clean -fd`, or force-push unless the user explicitly authorizes it.

## Daily Python warm-up — effective 2026-10-24

- Before starting or resuming another topic's interview question, check the synchronized `Phase 1/python/Progress.md` daily ledger using the user's Asia/Calcutta calendar date. Ask one Python coding exercise first if no substantive Python coding attempt has been evaluated for that day. Once per day across all topics/systems, not once per topic or chat; an explicit user override takes precedence.
- The user writes the solution before seeing reference code. Ask them to share code and, if run, output. Running is encouraged, not mandatory; distinguish reviewed code from verified execution. A genuine attempted solution counts toward the daily habit even if imperfect; discussion alone, an unanswered prompt or copied reference solution does not. Record score and weaknesses separately from daily completion.
- Resume an unanswered Python exercise across days rather than creating duplicates. Record actual completion date, question ID, evidence link and execution status. Do not infer a completed exercise from an earlier date. Check dates against the client timezone, not the shell clock.
- Python runs in parallel and does not replace, renumber or consume the current topic's question quota. Preserve its pending question and return to it after evaluating the warm-up. Current return point is Kubernetes Q12 until that changes.
- Maintain Python questions, user code (when supplied), feedback, coverage and daily ledger. Create a canonical QNN answer file only after an attempt. Evaluate correctness, edge cases, readability and practical safety at the existing four-year baseline; include concise feedback, score and subjective answer-acceptance estimate. Adapt breadth and retest weaknesses. Do not execute scripts that modify external/production systems merely to grade them.
- Commit records locally following the usual synchronization workflow; push only when explicitly requested. No automatic daily reminders are implied.

## Python explanation format

- Keep Python answer/explanation files very concise and directly useful: brief task, linked user code, compact dated score/attempt history, actual mistakes with fixes, minimal reference code and one-line test summary. Preserve technical requirements, material deductions and original/revised scores; remove repetitive prose and stale next-step instructions.
- Add at most a few short relevant theory Q&As or library notes when useful (for example split semantics, context managers, json or pathlib). Avoid general tutorials, unnecessary diagrams and repeating correct user code when a link or focused excerpt is enough. Do not reveal pending-question solutions. This Python-specific compact format takes precedence over the generic answer layout.

## Python user-code files

- Use `Phase 1/python/my_codes/` (the user's My Code directory), preserving its existing spelling. Before evaluating Python, read the corresponding on-disk file and relevant files the user identifies; do not rely solely on chat code or an earlier snapshot.
- Follow existing names: `Q1.py`, `Q2.py`, etc. Map canonical question Q01 to `my_codes/Q1.py`. For a newly asked exercise, create its file only if absent using exclusive creation; include at most prompt comments, never a prefilled solution. Resume an existing file without truncating or replacing it. For retries, reuse the mapped file unless the user chooses a separate file.
- Never edit, format, fix, rename or overwrite user-written Python code. Provide suggestions so the user can make changes. Testing must preserve source files and avoid generated artifacts in the user's code directory; execute only after inspecting safety and use an isolated copy when necessary.
- Save evaluation and corrected reference solution separately in `questions/QNN-<topic>.md` after an attempt. Link the exact `../my_codes/QN.py` file, cite relevant lines/snippets, and map each demonstrated mistake to its explanation and correction. Preserve the original attempt evidence (relevant snippets and commit reference), score and dated reassessments as the user revises code; a mutable link alone is not historical evidence. If correct, say so rather than inventing gaps.
- Track the code path, evaluation status and execution evidence in Python Progress.md. Finding a file does not by itself mean it has been evaluated or that the daily warm-up is complete. A workflow-only request does not automatically request grading.

## Interview practice

- Observability is integrated into other topic scenarios, not a standalone assessment cycle or roadmap completion checkbox. Maintain `Phase 1/observability/Progress.md`, `Feedback.md` and `questions/README.md` with links to canonical answers and evidence-based coverage. Do not duplicate questions or reuse overall topic scores as observability subscores; leave unassessed metrics N/A. Preserve current topic limits and pending questions.

- For Terraform answers, include short HCL configuration blocks only when they clarify the scenario or fix. Always label Terraform configuration fences with `hcl` for syntax highlighting; keep command fences labeled with their actual shell. Prefer minimal focused excerpts with one brief purpose statement; label incomplete excerpts and placeholders. Keep explanations concise without dropping technical details, safety conditions or verification. Omit configuration blocks when commands or prose already explain the issue. Preserve scores and attempt history when improving examples.

- Every answer flowchart must use a colorful Mermaid layout from `Flowchart-Templates.md` (linear, troubleshooting or pipeline). This applies to all existing and future topics, including supplementary guides. Adapt labels and branches to the actual scenario; retain the shared readable palette, concise labels and purposeful symbols/emojis. Do not use plain-text/ASCII flowcharts. Preserve technical meaning, command examples, scores and history when changing presentation.

- Keep the entire saved answer compact, intuitive and technically sufficient for a senior interview. Use a short spoken answer, one useful flowchart, brief sections and purposeful emojis/tables. Include only the most useful, commonly used commands needed to diagnose, mitigate and validate this specific scenario; do not turn the answer into an exhaustive runbook or command catalog. Omit incidental commands (such as listing pod labels), redundant variants, and speculative branches unless essential to the scenario. Explain each retained command/group's purpose and key evidence briefly beside it. Preserve important reasoning, production trade-offs, rollback safeguards and recovery criteria in concise language; senior depth comes from decisions, not command volume. Keep essential commands visible, label state-changing examples, explain placeholders once, and never execute illustrative production commands. Preserve scores and attempt history when revising presentation.
- Ask one scenario-based question at a time, suited to approximately four years of DevOps / Platform experience targeting senior and SRE roles. Wait for the answer; do not reveal hints or the correct answer beforehand.
- Evaluate against a four-year DevOps / Platform Engineer experience baseline. Assess technical accuracy, relevant coverage, clear communication, troubleshooting, safe mitigation and recovery verification. Senior-level depth remains coaching guidance; do not require staff/architect-level breadth or every detail of the reference answer for full credit.
- Distinguish incorrect or unsafe reasoning, important omissions, minor command-syntax slips, and optional advanced improvements. Weight deductions by their effect on solving the scenario; avoid double-counting the same gap or penalizing concise answers for omitting irrelevant commands. Credit correct reasoning explicitly. Use 9–10 for a strong, correct, safe and complete response at the four-year baseline; 7–8 for a sound response with limited gaps; 5–6 for relevant understanding with significant diagnostic or mitigation gaps; below 5 for major misconceptions or inability to address the central problem. Explain material deductions without inflating scores simply because the user challenges them.
- Give concise feedback, a score out of 10, and an answer-specific Interview Acceptance Probability. The percentage is a subjective coaching estimate, not a calibrated or overall hiring probability. Preserve historical scores; any reassessment must be explicitly dated and explained alongside the original, with aggregates clearly identifying which scores they use.
- Create `questions/QNN-<topic>.md` only after an attempt, with the scenario, concise interview-ready answer, troubleshooting/reasoning flow, key points, a colorful template-based Mermaid diagram if useful, and senior-level takeaways.
- Append actual feedback and update progress from evaluated attempts. Preserve prior scores and answers. Consolidate feedback after each 10 questions; adapt future questions to demonstrated gaps.
- Record the next pending question in progress so another system can resume it without duplication.
- Keep each topic's progress in its own `Phase N/<topic>/Progress.md`, including coverage, scores and separate revision/readiness activities. Keep the broad topic roadmap in the root README, linking to topic progress; do not mix unrelated topic checklists into a topic's progress file. Mark completed assessments with `- [x] ✅` only after a substantive attempt and evaluation, citing its question; leave pending, unassessed and explanation-only aspects unchecked. Coverage is not mastery: retain weak areas in the revision checklist until retesting demonstrates improvement. Update checked/total counts, question-cycle completion and evidence links after each evaluation; never present these as hiring/readiness percentages. Avoid an overall completion percentage while future phase scope is undefined. Preserve scores and history.
- Balance breadth with adaptation: prioritize unchecked aspects and avoid more than two consecutive questions centered on the same aspect unless the user explicitly requests it. Record weaknesses for spaced retesting rather than staying on one area. Combine related aspects when realistic, review coverage after each answer and each 10-question checkpoint, and extend the cycle if needed to cover all planned aspects. Do not reveal future question answers or change an already pending question merely to rebalance coverage.
- The user authorized continued questions beyond Q10 to close uncovered aspects and weaknesses. Follow the current topic's adaptive strategy in Progress.md; interleave fresh coverage with spaced retests, link retests to original gaps, and preserve old scores. Assess practical evidence interpretation as well as verbal explanations. Treat readiness targets as practice criteria, never guarantees or company-specific hiring probabilities; broader role readiness requires assessment beyond Kubernetes.

## After recording progress

1. Inspect `git status` and the changes. Fetch again and inspect incoming history before committing; if concurrent progress exists, protect local work and reconcile it using the same safe workflow above.
2. Stage the reviewed repository changes with `git add .` and commit with an accurate message, for example `Update Kubernetes interview progress - Q06`. Use the actual topic and question number. Do not make empty commits.
3. Stop after local recording/committing unless the user explicitly requests a push. Report pending local changes or unpushed commits.
4. Only when a push is requested, run `git pull --rebase origin main` again before pushing. Resolve any conflicts by preserving both histories and recheck affected records, numbering, and aggregates.
5. For that requested push, run `git push origin main`. If rejected because the remote advanced, fetch, inspect, rebase, validate, and retry without force-pushing.
6. Verify the final status and, if a push was requested and performed, the remote commit. Report any synchronization or push failure accurately; do not claim progress was saved remotely when it was not.

Apply this workflow to future phases and topics as well as Kubernetes. Future changes require explicit commits and pushes; Git does not automatically synchronize files.

## Phase 2 override from 15 December 2026

Follow Phase 2/README.md by Asia/Calcutta date. Pause Phase 1 and daily Python until the plan is successfully completed, then resume the previous Python method. Preserve all Phase 1 pending questions. Use only Phase 2 evidence for question selection, feedback, scores, retests, improvement and readiness. Grade each answer on its own merits against the four-year baseline. Never import Phase 1 judgments or comparisons.

After synchronization and before each question or continuation, remind the user of any unchecked past days and elapsed topic deadlines with unfinished work. State calendar days overdue and log overruns in the calendar. Warn before extending a block. Keep later dates fixed. Preserve unfinished questions for revision and prioritize today's scheduled topic. After the final deadline report unfinished work until completion.

Use the existing interview workflow in each Phase 2 topic. Ask one scenario at a time. Maintain dated feedback, coverage, scores, pending question and independent recovery evidence. Link shared answers without duplicating scores. Integrate observability. Review each block at its deadline, even below ten attempts. Record daily completion only from evidence. Push only on explicit request.

Phase 2 revision method agreed 15 December 2026. Start each topic from fundamentals. Review its dated minimum checklist first. Target four focused scenarios daily, one per aspect, one question at a time. Use the capacity and coverage rules in Phase 2/README.md. Four questions is a planning target. Add focused questions whenever important aspects lack evidence. After each answer give individual feedback, score, acceptance estimate and readiness evidence. Tick only substantively assessed aspects with a question link. Keep weak points open for revision. Track pace against daily slots and flag overruns. At set completion consolidate all attempts, average, strengths, outstanding weaknesses, recovery demonstrated within Phase 2 and readiness before moving on. If the deadline arrives first, explicitly report incomplete coverage and preserve it. Do not count shared evidence twice.

## All future RAG practice

Use Phase 2/rag/Progress.md for the 15 required areas and reading sequence. Calibrate to an AWS-focused DevOps/SRE engineer with 4+ years targeting RAG, MCP and Amazon Bedrock. Preserve the five scenarios. Use realistic short follow-ups for gaps, focusing on implementation ownership, design trade-offs, operations, diagnosis and verification. Keep advanced RAG patterns conceptual. Omit mathematical derivations, training internals and unrelated ML engineering. Distinguish deployed features from proposals. Before each new scenario provide relevant course paths, supplement missing material and wait for readiness. Keep untested aspects unchecked and review all 15 before closing the block.
