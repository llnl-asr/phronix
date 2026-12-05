---
name: phronix_exploration
description: Foreground -> background learning. Everything the agent does by hand (Bash, Python scripts, reads, edits) and every foreground turn is recorded and queued for the background learner, which turns it into capabilities and lessons. Load to mark the success point of a manual exploration (exploration_complete), or when you are the background learner working through the queue.
---

# Foreground work becomes capabilities

Cross-references: [[capability_builder]] [[lessons]] [[tools_parallel]]

## Rules
- In the foreground, use a capability before working anything out by hand. What you do by hand anyway (shell commands, Python scripts, reads, edits, fetches) is recorded automatically by hooks, per chat, across turns and sub-agents; nothing to call for that.
- The moment a manual exploration is verified to work (it builds, the run finishes, the probe answers, the fix holds), call `exploration_complete` with the goal and the verification, then keep working. Without it the end of the turn decides (enough manual steps, the last ones succeeded, the reply reports no failure).
- Every foreground turn is queued as well: what the user said there (a correction, a preference, a choice) is learning.
- A plain phronix install runs the background agents itself: `phronix sync hooks` installs the recorder, whose Stop hook starts `phronix-learner kick` (headless Claude Code) when work is due; `phronix-learner status` shows the queue and the runs. A project with a web UI (moirai-agents, rabbit-agent) runs them from its server instead.
- The background learner claims a batch, reads it with `exploration_list(status='claimed', forge=<run>, full=true)`, stages proposals, and closes every record with `exploration_mark`; `exploration_validate(forge=<run>)` at the end.

## Constraints
- The APPROVAL POLICY at the end of the learner's ask decides what happens to what it stages. Automatic (the default): apply what passes its checks (`capability_apply(id, confirmed=true)`, `lesson_decide(id, approve=true)`), keep the store consistent (one copy of each fact, no contradicting rules), and ask the user (`consolidation_ask`) only what the evidence cannot decide. Review (<P>_LEARN_APPROVAL=review): everything waits for the user.
- A background run is never recorded (its <P>_BACKGROUND is set): the learner does not learn from itself.
- Keep only the path that worked; no usernames, job ids or node names in what is proposed.

## Corner cases
- K1. `analysis.bypassed`: a capability already does this and the chat did it by hand. That is not `covered`: find why (it failed, lacked an option, was not known) and stage the fix.
- K2. Test maintenance, documentation and project development are NOT bypasses: editing tests, README, scripts/ or src/ (sed, heredoc Python patches, Write/Edit) is codebase work. The project's `dataset_read` classifier (registered in the project's engine bootstrap, `explore.register(kinds=...)`) matches any Bash/Read/Grep/Glob step whose text contains a dataset term (synthetic-scientific-data, timeseries/, surveys.csv, species_counts, environmental_observations, station_reference, derived_indicators, /weather_stations/, /marine-survey/), so a step that only patches a project file but names the dataset folder (e.g. a script's `--data` example) is flagged. Mark it bypassed only when the chat really read or queried dataset files by hand. For a false positive, `exploration_mark` still needs a proposal id (bypassed without one is refused, and `nothing` alone is refused while analysis.bypassed is set): use outcome='nothing,bypassed', capability = the capability the analysis named (e.g. 'dataset_catalog'), proposal = the id of the phronix_exploration proposal that documents or fixes this false positive (the latest applied one is fine), note = 'K2 false positive: <what the step really did>'. The lasting fix is narrowing the classifier regex in the project bootstrap; report it to the user, do not patch project code from a background run.
- K3. `analysis.self_edits` has two categories: (1) tool/capability defects — when a chat patches a capability's tool.py, validator, or skill because it failed or was wrong, report the defect with capability_update (mark `issue`); (2) normal project development — when building new features in the project's own codebase (web UI, CLI, libraries, infrastructure), these are expected work, not defects (mark `covered` if capabilities were used, `nothing` otherwise).
- K4. A record claimed by a run that died comes back after its claim expires; after three claims it stays until someone marks it.

## Parallel plan

Independent subjects in a batch are learned in parallel: lookups (knowledge_search, capability_get) for every candidate go out in one message. Sequential, and why: `exploration_mark` comes after the proposal it names exists, and `exploration_validate` after every mark. Larger fan-outs build on [[tools_parallel]].

## Corrector
Predictor `exploration_mark`, validator `exploration_validate`. A failed verdict names the record and the fix: mark what is unmarked, name the capability and proposal for new/update/bypassed. The same failure twice stops the loop: leave it for the user in the report.

## Self-heal
- `exploration_mark` refused: read the refusal, it names the bypass, gap or self-edit left unanswered; answer it and mark again.

## Self-learn
- Anything new explored here (workload, software, tool, system) becomes a capability: `capability_builder`, Rules.
