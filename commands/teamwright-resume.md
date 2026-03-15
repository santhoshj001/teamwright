---
description: >
  Recover an interrupted or stalled Claude Code agent team. Reads persisted task
  state from ~/.claude/tasks/<name>/, team config from ~/.claude/teams/<name>/config.json,
  and phase checkpoint from .claude/team-state.json. Presents a recovery summary and
  spawns replacement teammates for stalled tasks. Usage: /teamwright-resume <team-name>
  (no args = lists available teams).
argument-hint: <team-name>
---

# /teamwright-resume

Recover an interrupted Claude Code agent team from persisted state.

## Usage

```
/teamwright-resume <team-name>   — recover a specific team
/teamwright-resume               — list all available teams
```

---

## Recovery Workflow

### Step R0: Validate Input

If no team name provided:
- Glob `~/.claude/teams/*/config.json` — list all teams with their creation dates
- Show: "Available teams: [list]. Run /teamwright-resume <team-name> to recover one."
- Stop.

If team name provided, validate:
- Does `~/.claude/teams/<team-name>/config.json` exist?
- If not: "Team '<name>' not found. Available teams: [glob results]"

---

### Step R1: Read All Persisted State

Read ALL of the following simultaneously:

1. `~/.claude/tasks/<team-name>/` — all task files, their statuses (completed/pending/in-progress)
2. `~/.claude/teams/<team-name>/config.json` — original member list, agent IDs
3. `.claude/team-state.json` — phase checkpoint, `current_step`, `step_status`, `agents_created`, review flags
4. `.claude/CLAUDE.md` — team protocol, output directories
5. Scan each output directory listed in `team-state.json.output_dirs` — what files actually exist?

---

### Step R2: Diff Task State vs File State

For each task marked "completed" in the task list:
- Check if the expected output file actually exists in the output directory
- If task says "completed" but file is missing → flag as **PHANTOM COMPLETION**
- If task says "in-progress" but file exists and looks complete → flag as **STALLED STATUS**

This diff gives ground truth about what work is actually done.

---

### Step R3: Present Recovery Summary

Show a structured summary:

```
Team Recovery Summary: <team-name>
───────────────────────────────────
Phase reached: Step <N> (<step_status>)
Agents created: [list from agents_created[]]
Tasks total: X | Completed: Y | Pending: Z | Stalled: W

Stalled tasks:
  - <task-name> (assigned to <role>) — output file missing at <path>
  - <task-name> (assigned to <role>) — status stuck as in-progress

Phantom completions (marked done but files missing):
  - <task-name> → expected at <path>

Recovery action:
  Resume from Step <N> (step_status was <in_progress|done>)
  → in_progress: restart Step N from scratch
  → done: jump to Step N+1
```

---

### Step R4: Confirm and Execute

AskUserQuestion: "Resume from Step <N>? Spawn fresh teammates for stalled tasks? (yes/adjust/abort)"

If approved:

1. **For stalled tasks:** Spawn replacement teammates with a spawn prompt that includes:
   - Role description
   - Completed file inventory (what already exists in their output dir)
   - Remaining task list
   - Team protocol from `.claude/CLAUDE.md`
   - Recovery section: "This is a recovery session. Skip any task whose output file already exists."

2. **For phantom completions:** TaskUpdate the task back to "pending", re-assign to a fresh teammate

3. **Resume from checkpoint:**
   - If `current_step` was in-progress → re-run that step from scratch
   - If `current_step` was done → advance to next step and continue

4. **Set task persistence:** Ensure `CLAUDE_CODE_TASK_LIST_ID=<team-name>` is active so new tasks persist

---

### Step R5: Post-Recovery

After all stalled tasks are re-assigned:
- Update `.claude/team-state.json`: add `"recovery_count": N, "last_recovery": "<ISO-8601>"`
- Show: "Recovery complete. Team <name> resumed from Step <N>. Spawned <X> replacement teammates."
