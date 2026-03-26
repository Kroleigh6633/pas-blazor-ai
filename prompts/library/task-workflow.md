# Prompt: Task Decompose → Validate → Implement Workflow

**When to use**: Starting any implementation task. Before any code is written.

---

## Step 1 — Create and decompose

```
Create a task for: {what you want to build}

Use create_task to register it as a GitHub issue, then decompose_task until all
children have confidence >= 0.95 and each targets a single file.
```

---

## Step 2 — Score and route

```
Score task #{ghId} using score_task_confidence with:
- taskDescription: {task body}
- targetFile: {the single file}
- blastRadiusDepth: {from get_blast_radius if known}

Then route_task with the complexity and risk scores to determine the right model.
```

---

## Step 3 — Set active task

```
Update the active_task memory block with:
{
  "ghId": {number},
  "title": "{title}",
  "body": "{full task description — be specific}",
  "confidence": {score},
  "targetFile": "{path}",
  "status": "in_progress"
}
```

The pre-tool-use hook reads this block before every Write/Edit. If it is not set,
no confidence or Ollama gate runs.

---

## Step 4 — Ollama will gate automatically

The hook calls Ollama before the first Write. If the task is ambiguous:
- The hook blocks the write
- Ambiguities are written back to the active_task block
- Resolve them by updating the task body and trying again

If Ollama blocks and you believe the task is clear:
```
The active_task has ambiguities: {list them}.
Update the task body to address each one explicitly, then update_memory_block
for active_task with the clarified version.
```

---

## Step 5 — After implementation

```
Mark task #{ghId} as done: update_task_status ghId={number} status=done

Score the output: score_output rubricId=code_quality measurements={
  test_coverage: {coverage pct as 0-1},
  single_file_rule: {1 if one file, 0 if more},
  pattern_adherence: {0-1 estimate}
}

Update the recent_decisions memory block with what was built and why.
```

---

## Full workflow in one prompt

```
I want to implement: {feature description}

1. create_task: title="{title}", body="{detailed description}", type="feature"
2. decompose_task until confidence >= 0.95 and single file per task
3. For the first task: score_task_confidence, then route_task
4. update_memory_block key=active_task with the task details
5. Proceed — the validation gate will run automatically before any write
```

---

## When the gate blocks you

The gate will block if:
- Confidence < 0.95 → decompose further
- Task is blocked → resolve blockers first
- Ollama says ambiguous → clarify the task body

The gate never blocks on infrastructure failure (Ollama down) — it logs a warning
and allows. Confidence and status checks always run regardless.
