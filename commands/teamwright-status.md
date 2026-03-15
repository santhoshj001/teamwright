---
description: >
  Show the current state of an active or named Claude Code agent team. Displays
  task completion, active teammates, blockedBy dependency status, and output
  directory contents. Usage: /teamwright-status [team-name] (no args = active team).
argument-hint: [team-name]
---

# /teamwright-status

Show the live status of a Claude Code agent team.

## Usage

```
/teamwright-status             — show active team status
/teamwright-status <name>      — show status for a specific team by name
```

---

## Status Workflow

### Step S0: Identify Team

If no name provided:
- Read `.claude/team-state.json` → get `team_name`
- If no team-state.json: "No active team found in this directory. Run /teamwright-resume to recover a named team."

If name provided:
- Check `~/.claude/teams/<name>/config.json` exists
- Check `~/.claude/tasks/<name>/` exists

---

### Step S1: Read Current State

Read simultaneously:
1. `~/.claude/tasks/<team-name>/` — all task files and statuses
2. `~/.claude/teams/<team-name>/config.json` — member list
3. `.claude/team-state.json` — phase, review flags, agents_created
4. Each output directory in `output_dirs` — list files present

---

### Step S2: Present Status Report

```
Team Status: <team-name>
───────────────────────────────────
Phase: Step <N> | Status: <in_progress|done> | Launched: <yes/no>
Review flags: design_review: <✓/✗> | self_validation: <✓/✗> | deep_review: <✓/✗>

Task Completion:
  ✓ <task-name> — <role> — output: <file> (exists ✓)
  ⧖ <task-name> — <role> — status: in_progress — output: <file> (missing ✗)
  ○ <task-name> — <role> — status: pending — blocked by: <task>

Active Teammates:
  <role> → current task: <task-name>
  <role> → idle (no in-progress task assigned)

BlockedBy Dependencies (unresolved):
  <task-name> waiting for: <task-name> (status: <pending/in-progress>)

Output Directories:
  <role>: <path>/ — <N> files present
  <role>: <path>/ — empty ⚠

Agents Created:
  ✓ <role> at .claude/agents/<role>.md
  ✗ <role> — not yet created
```

---

### Step S3: Surface Actionable Warnings

After the status table, show any actionable warnings:

- **Empty output dir for a completed role:** "Warning: <role> task is 'completed' but output dir is empty — possible phantom completion. Run /teamwright-resume to investigate."
- **Idle teammate with pending tasks:** "Note: <role> is idle but has pending tasks. Check if they are blocked."
- **All tasks complete, team not marked launched:** "All tasks done. Did you mean to run /teamwright-status to close out the team?"
