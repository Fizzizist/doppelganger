---
name: dg-test-plan
description: "Explore codebase, create abstraction test plan, create feature branch, create doppelganger(dg) branch, post plan as dg branch comment. Everything lives on the dg branch from this point forward. Usage: dg-test-plan 42"
argument-hint: "<issue-number>"
---

# dg-test-plan - Plan, Branch, and Comment on Doppelganger Branch

**User input:** $ARGUMENTS

This command is strictly for **planning**. Do NOT write any code - no file edits, no file writes.

## Global Rules

1. **Doppelganger as shared memory** — Plans, reviews, assessments, and progress are written as branch/issue comments so any future session can pick up context.
2. **HTML markers** — Use `<!-- dg-plan -->` as the first line of plan comment bodies for reliable discovery.
3. **Safe git** — Never use `git add -A` or `git add .`. Stage files by name. Never stage secrets.
4. **Task tracking** — Use the `update_task` tool to show progress through multi-step commands.
5. **Project conventions** — Check for CLAUDE.md, AGENTS.md, and CONTRIBUTING.md before planning.

## Specific Rules

- **Planned Tests Should Test Behavior, Not Implementation** - Test cases must be written from the caller/user perspective. This means testing public functions, endpoints, APIs, etc. _Never_ test the internals of an abstraction layer.
- **No Test Case Duplication** - Do not write tests that duplicate existing tests. If a test already exists for a behavior, do not write another one.
- **Test Cases Should be for Behavior of the Specific Abstraction Layer** - Each test case must be for the specific abstraction layer. Don't plan for a test that tests an underlying abstraction layer's behavior. For example, don't test a service layer's behavior through an API view test.

## Step 1: Set up task tracking

- title: "read", description: "Read issue and context" <-- start here
- title: "explore", description: "Explore codebase"
- title: "test plan", description: "Draft test plan"
- title: "assess", description: "Independent assessment of plan"
- title: "user-feedback", description: "Iterate on plan with user feedback"
- title: "branch", description: "Create branch and write dg branch"

## Step 2: Read the issue

```bash
dg issue read <number>
```

Parse everything: problem statement, constraints, requirements, acceptance criteria, prior discussion, any existing assessment comments (look for `<!-- dg-assessment -->`).

Update task: read → completed, explore → in_progress.

## Step 3: Read project conventions

Check for and read (first found):
- CONTRIBUTING.md, DEVELOPMENT.md, .github/CONTRIBUTING.md
- CLAUDE.md, AGENTS.md

Extract relevant guidance: abstraction layers, testing expectations, coding conventions.

## Step 4: Explore the codebase

Launch 2-3 Explore subagents in parallel. Use `implement` role or `default` if not defined.
- **Similar features**: Find existing code that solves related problems, trace implementation patterns
- **Architecture**: Map out the project's abstraction layers.
- **Integration points**: Identify where new code connects to existing systems

Include project conventions in each agent's context. Each agent returns 5-10 key files. Read all identified files.

Update task: explore → completed, plan → in_progress.

## Step 5: Draft the plan

Draft a test plan for each abstraction layer of the program:

- For each layer, identify the behavioral changes needed to achieve the acceptance criteria in the issue.
- Your plan should list a set of test cases per abstraction layer with the specific behavioral changes to be tested. 
- An LOC estimate should be given for each layer including totals for test LOC and implementation LOC.
    - If estimated implementation LOC is greater that 500, suggest to the user that this task should be broken up.

Update task: plan → completed, assess → in_progress.

## Step 6: Independent assessment

Launch the `independent-assessor` subagent (MD file available in .agents/skills/dg-test-plan/). Give the agent the path, _don't read the MD file yourself_.

Provide the assessor with:
- The full drafted test plan
- The branch context (title, body, comments)
- Instructions to **read the actual code** for each layer and verify independently

The assessor classifies each finding as:
- **Genuine Behavioral Change** — Sound behavior.
- **Implementation Detail** — Not an actual behavior.
- **Wrong Abstraction** — Sound behavior, but testing at the wrong abstraction layer.

Based on the assessor's classifications, modify your test plan draft accordingly.

Update task: assess → completed, user-feedback → in_progress.

## Step 7: User feedback

After assessment is complete, present your drafted plan to the user. Iterate on the plan with any feedback from the user until they are satisfied, and approve it. Once approved, move to the next step.

Update task: user-feedback -> completed, branch → in_progress.

## Step 8: Create branch and draft PR

```bash
# Derive branch name from issue
# Format: <issue-type>/issue-<N>-<slug> (slug = 3-5 words from title, lowercase, hyphens) (issue-type = feature, bug, etc.)
git checkout -b <issue-type>/issue-<N>-<slug>

cat > /tmp/dg-plan.md << 'DG_EOF'
<!-- dg-plan -->
## Implementation Plan

<full plan content>

---
*Plan created by doppelganger*
DG_EOF
dg branch create <issue-number> < /tmp/dg-plan.md
```

Update task: branch → completed.

Suggest next step: implement the plan with `/dg-red-tests` when ready.
