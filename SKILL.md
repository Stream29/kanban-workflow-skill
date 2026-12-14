---
name: kanban-workflow
description: Use with multi-step work or when asked to consume a kanban/executable queue.
---

# Kanban Workflow

Reuse existing project task locations, or create `/tmp/kanban-<topic>` when absent.

```kotlin
@file:Import("../agent-script/SKILL.md")

enum class Phase(val dir: String) {
    Discussion("kanban/discussion/"),
    Planning("kanban/planning/"),
    Executable("kanban/executable/"),
    Active("kanban/active/"),
    Done("kanban/done/"),
}

/**
 * Markdown document named `YYYY-MM-DD-title.md` (stable unique filename across phases).
 * Tasks form a tree via [parent] and [subtasks]: decomposed work, subagent delegations,
 * and shared resource locks are standalone child [Task] documents imported by [script].
 */
data class Task(
    val fileName: String, // YYYY-MM-DD-title.md
    var phase: Phase,
    val script: TaskScript, // # Task Script (fenced kotlin block written in AgentScript)
    val state: TaskState,   // # Task State (context, resume state, collaboration docs, memory)
    val parent: Task? = null,
    val subtasks: List<Task> = emptyList(),
    val dependencies: List<Task> = emptyList(),
)

/** Edit kanban/Draft.md (standalone `---` marks a prompt boundary) only when explicitly asked. */
fun promoteDraftItem(draftFile: Path = Path("kanban/Draft.md"), item: DraftItem): Task {
    val task = `Create Task document in`(Phase.Discussion, item.initialIntent)
    `Remove only promoted item from`(draftFile, item)
    return task
}

fun runTaskLifecycle(task: Task) {
    `Wait for user to confirm`(task)
    task.moveTo(Phase.Planning)
    while (!task.isFullyPlanned || task.hasBlockers) {
        `Fill details, update script/subtasks with user intent, and record decisions`(task)
    }

    // Eligible for Executable even if tasks in [task.dependencies] are unfinished.
    task.moveTo(Phase.Executable)
    runExecutableTask(task)
}

fun runExecutableTask(task: Task) {
    `Wait until all`(task.dependencies).`reach`(Phase.Done)
    task.withFlock {
        if (claimExecutableTask(task)) runActiveTask(task)
    }
}

private fun Task.isReady() = phase == Phase.Executable && dependencies.all { it.phase == Phase.Done }

/** Hold one stable per-card flock, independent of phase path, from claim through execution. */
private fun claimExecutableTask(task: Task): Boolean {
    if (!`Reload card and dependencies; verify uniqueness and authorization`(task) || !task.isReady()) return false
    task.moveTo(Phase.Active)
    `Record owner`(task)
    return true
}

/** Resume Active only under the same lock, by its owner or after explicit handoff. */
private fun runActiveTask(task: Task) {
    // Advance /*PC*/; on block or interruption keep Active and release resources. Children hold their own flocks.
    `Execute task.script and wait for child task.subtasks unless asked not to`(task)
    `Verify deliverables and required acceptance`(task)
    // When commits are authorized, commit completed work incrementally per task/milestone instead of piling up dirty diffs.
    task.moveTo(Phase.Done)
}

/** Explicit worker assignment only. Frontier and running work are views, not new task records. */
suspend fun consumeExecutableQueue(board: Path, watch: Boolean = false) {
    // Confirm once via ask-user: scope including arrivals, limits and delegation (no default agent).
    val policy = `Resolve dispatch policy`(board, watch)
    while (true) {
        `Apply user changes to admission, watch and execution independently`(policy)
        // On entry and after each wake, recover owned or handed-off Active cards under their flocks.
        // Match agents and terminals to script positions before retrying any uncertain operation.
        val state = `Reconcile cards, actual results, running operations and available resources`(board)

        // F(A): steps enabled by each owned script's /*PC*/, dependencies and verified outputs.
        // A child result enables parent review, not automatic Done. Block only dependent steps.
        val frontier = `Find enabled steps of runActiveTask`(state.owned)
        // Admission proposes claims only; exclude templates, resource-only cards and assigned children.
        val claims = if (policy.acceptsNewTasks)
            `Propose authorized queue claims`(state.queue.filter { it.isReady() }, policy)
        else emptySet()

        // Greedily maximize safe parallelism (decompose orthogonal slices when helpful), respecting priority and avoiding starvation.
        // Check writes and resources against running AND selected work; do not serialize whole cards over light write
        // overlap or heavy build contention—edit in ephemeral per-task worktrees (skip heavy builds there),
        // then integrate into the primary checkout for consolidated serial verification.
        // Count cards and children together; a waiting parent keeps its card lock but no execution slot or child resources.
        val candidates = (frontier + claims) - state.running
        val batch = `Select compatible work`(candidates, state.running, state.resources, policy)
        if (batch.isNotEmpty()) {
            // Claim via claimExecutableTask under the stable flock; retain it through runActiveTask.
            // Delegate only through the parent script to a user-chosen agent, within scope.
            // Child cards specify deliverables, dependencies, writes and resources and own their locks.
            `Start and track without a batch barrier; release step resources on every exit`(batch)
            // Recheck stale claims; defer contention until the relevant lock or state changes.
            continue
        }
        if (state.running.isEmpty()) {
            `Report changed outcomes and blockers`(state)
            if (!policy.watch) return
        }
        `Subscribe, recheck, then await instructions, progress, board or resource changes`(board, state)
    }
}
```
