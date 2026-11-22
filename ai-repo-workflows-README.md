
# Workflows

Multi-step processes a worker follows in this repository. Each is a sequence of commands
and the facts that make each step correct, not a rule: the rules live under `../rules/`
and the workflows show when to apply them.

| workflow | when |
|---|---|
| [`task-lifecycle.md`](ai-repo-workflows-task-lifecycle) | every session: start, orient, checkpoint, check, hand over or finish |
| [`plan.md`](ai-repo-workflows-plan) | the repository has a plan under `../project/` and work is taken from it |
| [`delivery.md`](ai-repo-workflows-delivery) | a change goes to `master`: a pull request with auto-merge, merged by GitHub when the required check is green |
| [`continuity.md`](ai-repo-workflows-continuity) | resuming after a session ended, or leaving work for one that has not begun |
| [`a-decision-reads-the-store.md`](ai-repo-workflows-a-decision-reads-the-store) | a planning decision should come from recorded history (the panel's store) instead of a constant or one snapshot |
| [`ai-battle-last-place-diagnosis.md`](ai-repo-workflows-ai-battle-last-place-diagnosis) | a PrismaticAI configuration ended last, went bankrupt or stalled in the AI battle, and the cause should become a bot fix |


<details><summary>Record metadata (11 fields)</summary>

```yaml
schema: context/v1
id: ai.repo.workflows
kind: context
title: Workflows
description: The multi-step processes a worker follows here, and when each applies.
status: active
scope: subtree
providers:
- '*'
audience:
- human
- agent
composition: extend
order: 100
```

</details>
