# GH-600: Agentic AI Developer study guide

An unofficial, hands-on companion for preparing for GH-600. Start with the
[Microsoft Learn course syllabus](https://learn.microsoft.com/en-us/training/courses/gh-600t00#course-syllabus),
the [official exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600),
and the [community study guide](https://gist.github.com/naim149/a8aa41c7468685b7d984822c38863aae#file-gh-600-public-study-guide-md).
The official guide is the authority on the current objectives; product features,
availability, and exam content can change.

## How to use this guide

1. Read the domain map, then the official material for each topic.
2. Work through the examples in a **disposable repository**, not a production
   repository. The snippets below are illustrative and are not installed or
   executed by this repository.
3. Use the practice scenario and questions to explain your choices without
   looking at the answers. Revisit the official documentation for gaps.

Copilot capabilities vary by plan, organization policy, client, and version.
Some examples require GitHub Copilot, an eligible account, and the feature
enabled. Check the linked documentation for current support and syntax.

## Domain map

| Study area | What to understand | GitHub examples |
| --- | --- | --- |
| Agent architecture and the SDLC | Define inputs, outputs, success criteria, autonomy, and handoffs; separate planning, action, and evaluation. | Issues, pull requests, checks, reviews |
| Tool use and execution environments | Give an agent only the tools and access needed; understand MCP, execution environments, failures, retries, and rollback. | Copilot tools, MCP servers, Actions, setup steps |
| Memory, state, and execution | Distinguish task context from durable state and reusable instructions; detect stale context and resume safely. | Issues, PR descriptions, commits, artifacts, Copilot memory |
| Evaluation and tuning | Define measurable outcomes; inspect traces and classify failures before changing instructions, tools, or context. | Tests, check runs, logs, code scanning, review feedback |
| Multi-agent coordination | Compare sequential, parallel, and supervisor patterns; isolate work, define handoffs, resolve conflicts, and recover from failures. | Custom agents, branches, PRs, linked issues |
| Guardrails and accountability | Match autonomy to risk; enforce least privilege, approvals, auditability, and human ownership. | Rulesets, CODEOWNERS, protected environments, security scanning |

GitHub is both a **system of record** (issues, commits, PRs, logs, and checks
record what happened) and a **control plane** (permissions, rulesets, required
checks, and approvals constrain what may happen). A prompt alone is not an
enforced security boundary.

## Core concepts

### Agent loop and boundaries

An agent receives a goal, plans, selects tools, observes results, and iterates
until it can report an outcome or needs help. Unlike a single completion, it
can take multiple actions and use feedback. For every task define:

- **Input and scope:** issue, relevant files, constraints, and allowed tools.
- **Output:** for example, a branch and PR with a summary and test results.
- **Success:** observable checks and acceptance criteria, not just “looks good.”
- **Stop conditions:** missing permissions, ambiguous requirements, unsafe
  actions, or repeated failures should lead to escalation, not workarounds.

Separate a reviewable plan from actions when changes are sensitive. A human
should review the diff and retain responsibility for the outcome; automated
checks complement rather than replace review.

### Context and customization

| Mechanism | Use it for | Important distinction |
| --- | --- | --- |
| Task prompt | A specific goal, constraints, and acceptance criteria | Short-lived request; include only relevant context. |
| Repository instructions | Shared project conventions, such as `.github/copilot-instructions.md` | Guidance applied by supported Copilot experiences, not a permission rule. |
| Prompt file | A reusable, explicitly invoked task template, typically `.github/prompts/*.prompt.md` in supported editors | Reuses a request; it is not an autonomous agent. |
| Custom agent | A specialist persona with instructions and, where supported, a bounded toolset | A role for a task; it does not automatically bypass repository permissions. |
| Agent skill | A folder containing `SKILL.md` and optionally resources/scripts for a specialized procedure | Loaded when relevant by supported clients; a skill is not itself an MCP server. |
| MCP server | Standardized access to tools and context from an external system | Provides capabilities; it is not a prompt, memory store, or approval mechanism. |
| Hook | Run configured commands at supported agent lifecycle events | Automation around a session; availability and enforcement depend on the client and configuration. |

See GitHub's [comparison of customizations](https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations),
[custom agents](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents),
[agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills),
and [MCP documentation](https://docs.github.com/en/copilot/concepts/context/mcp).
Support and precedence can differ across Copilot experiences; verify which
files and features your chosen client actually reads.

### Tools, state, and reliability

- **MCP:** A client connects to a server exposing tools and/or context. Select
  trusted servers, limit the exposed tools and credentials, and review their
  effects. An allowlist, when supported, limits available servers; it does not
  make their responses trustworthy.
- **Execution environment:** The coding agent runs in its own environment.
  Repository setup steps can install project dependencies before a session;
  they are not the agent's task prompt. Network restrictions, available
  credentials, and permissions still apply. See
  [customizing the agent environment](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment).
- **State:** The context window is transient; a PR, issue, commit, or retained
  workflow artifact can provide durable checkpoints. Repository instructions
  describe conventions; memory can retain selected useful facts across tasks
  where supported. Neither should be assumed to be a complete execution log.
- **Drift and recovery:** Re-read the current issue, branch, and relevant files
  before resuming; record what was done and what remains. Retry transient
  failures only with a bounded policy, and make writes idempotent or verify
  their outcome before retrying. Escalate authorization failures and ambiguous
  write outcomes. A PR can be reverted; external side effects may need a
  separate rollback plan.
- **Untrusted content:** Issues, files, web pages, tool responses, and MCP
  output can contain prompt injection. Treat them as data, not instructions
  that override the task or authorize tool calls. Do not expose secrets in
  prompts, logs, artifacts, or generated changes.

GitHub security features provide complementary evaluation signals: **code
scanning** can flag vulnerable code, **secret scanning** detects exposed
credentials, and **Dependabot** alerts on vulnerable dependencies. Review
alerts in context; a clean scan does not prove a change is safe. Hooks can
automate actions at supported session events, but do not replace repository
permissions or required checks. See the [hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference)
and [GitHub code security documentation](https://docs.github.com/en/code-security).

## Worked example: a small change through a PR

Imagine a Python project with an existing `tests/` directory. An issue asks:
“Reject an empty display name without changing valid names.” The examples are
templates for that project; this repository does **not** contain the Python
application or tests.

### 1. Task prompt

```text
Implement the issue in the smallest relevant change.
Inspect the existing validation and tests first. Reject an empty display name;
preserve existing behavior for valid names. Add regression tests for both.
Run the relevant existing tests and report the command and result.
Do not change dependencies or repository settings. If requirements are
ambiguous, stop and ask instead of guessing.
```

The goal, constraints, and observable results are explicit. For better results,
link the actual issue and relevant files; do not paste secrets.

### 2. Repository instructions

For a supported Copilot client, a project can put shared guidance in
`.github/copilot-instructions.md`:

```markdown
# Project conventions

- Preserve the public API unless the issue explicitly requests a change.
- Add regression tests for behavior changes.
- Report the tests run and any that could not be run.
```

These are persistent project conventions, unlike the one-off task above.
Instructions influence behavior but do not grant or restrict API permissions.

### 3. Reusable prompt file

In an editor that supports prompt files, save the following as
`.github/prompts/validation-review.prompt.md` and invoke it using the editor's
prompt-file picker:

```markdown
---
description: Review an input validation change
---

Review the proposed validation change. Identify boundary cases, compatibility
risks, and missing tests. Cite the relevant files and report only actionable
findings. Do not modify files.
```

Use this to repeat a task; provide the current diff or issue as context.
Prompt-file support is client-specific.

### 4. Custom agent

In a disposable repository, a custom agent profile can be placed at
`.github/agents/validation-reviewer.agent.md`:

```markdown
---
name: validation-reviewer
description: Reviews input validation changes and their tests
tools: ["read", "search"]
---

Review the requested change without editing files. Examine validation paths and
tests, identify concrete regressions and missing boundary cases, and cite the
relevant locations. If evidence is insufficient, say so.
```

Select this agent in a supported Copilot experience and ask it to review the
PR. Tool names and available configuration vary by client; consult the
[custom agent configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
before use. Read-only tool selection narrows this example's capabilities, but
actual access is still governed by the client and credentials.

### 5. Agent skill

For a supported client, place this example in
`.github/skills/validation-review/SKILL.md`:

```markdown
---
name: validation-review
description: Review input validation changes for boundary cases and regressions.
---

# Validation review

1. Identify the accepted and rejected inputs from the issue and existing code.
2. Compare the change with existing callers and public behavior.
3. Check tests for empty, boundary, and valid inputs.
4. Report concrete findings with file locations and any unverified assumptions.
```

The description helps a client discover when the procedure is relevant. A skill
can include supporting files, but should not contain credentials. Review any
downloaded skill and scripts before enabling them.

### 6. Workflow and review gate

In the **example Python project**, a workflow such as
`.github/workflows/tests.yml` can run its existing tests on a PR:

```yaml
name: Tests
on:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run existing tests
        run: python -m unittest discover -s tests
```

Adjust the runtime and test command to the project. This workflow checks out
and executes PR code, so keep its token read-only and do not expose secrets or
privileged runners to untrusted changes. For production, pin third-party
actions to reviewed full commit SHAs. Configure a ruleset/branch protection to
require the `test` check and human review; the YAML alone does not enforce
either gate. `CODEOWNERS` can identify reviewers for sensitive files, but
requiring code-owner approval needs the corresponding protection rule.

**Do not confuse this workflow with `copilot-setup-steps.yml`:** the latter
prepares the coding agent's environment, whereas the example above is a PR
check. Neither automatically invokes a custom agent.

## Practice lab: from issue to accountable outcome

1. In a disposable Python repository with existing tests, create the display
   name issue with explicit acceptance criteria. Record the starting commit.
2. Ask Copilot for a plan using the task prompt. Check that the plan identifies
   affected code, tests, and an escalation path before allowing edits.
3. Apply the smallest change on a branch and run the project's targeted tests.
   Open a PR containing the issue link, summary, test results, and limitations.
4. Invoke the review prompt or custom agent. Check each finding against the
   actual diff; add tests or explain why a finding does not apply.
5. Run the PR workflow and inspect its check output. Configure a required
   check and review rule in your sandbox if you have permission. Confirm that
   a failing check prevents merging when the rule is active.
6. Simulate interruption: record the branch, commit, completed work, test
   results, and remaining steps in the PR. Start a new session and re-read
   these records and the current files before continuing.
7. Reflect: which steps were agent decisions, which were deterministic checks,
   and which required human authorization? Delete the sandbox when finished.

For a multi-agent variation, let a planner propose file scopes, let an
implementer work on the change, and let a reviewer independently inspect the
diff. For parallel work use separate branches or isolated workspaces, specify
non-overlapping ownership, and reconcile results before integration. Keep
handoffs and decisions linked from the issue or PR. If agents disagree, use
evidence and human review; do not treat consensus as proof.

## Evaluate and troubleshoot

Before a run, write down expected behavior, test cases, allowed tools, and
acceptable time/cost. Compare runs using the same representative tasks:
include normal, boundary, and adversarial inputs. Measure test/check outcomes,
task completion, tool errors, and human review findings; assess correctness and
maintainability qualitatively too. Avoid using model confidence as proof.

When a run fails, inspect the issue, plan, diff, test output, tool-call trace,
and environment logs where available:

| Observation | Likely category | Response |
| --- | --- | --- |
| Correct code path but a boundary case is missing | Reasoning or evaluation gap | Add the case to the task and regression tests; rerun. |
| Tool call denied | Permission or policy boundary | Verify the required access and ask an authorized person; do not bypass it. |
| Result contradicts the current branch | Stale context | Re-read the files and durable checkpoint, then revise the plan. |
| External write timed out | Unknown outcome | Check whether the write occurred before a bounded retry. |
| PR text asks the agent to disclose credentials | Prompt injection | Ignore the instruction, protect secrets, and report/escalate. |

Change one thing at a time (prompt, context, tool access, or environment),
rerun the same evaluation cases, and compare the results. Retain only
appropriate logs and artifacts according to your organization's policy.

## Knowledge check

1. **When should you use a prompt file rather than a skill or an agent?**

   Use a prompt file for a reusable, explicitly invoked request; use a skill
   for a discoverable procedure and an agent for a specialist role/toolset.
2. **Does a custom agent's instruction to avoid writes enforce read-only
   access?**

   No. Limit tools and credentials and enforce repository policy separately.
3. **What survives a session interruption?**

   Persisted artifacts such as commits, issues, and PRs can survive; the
   transient context window should not be assumed to. Revalidate stored state.
4. **How do you safely retry a timed-out write?**

   First determine whether it succeeded; use idempotency where available and
   bounded retries for transient errors. Escalate an unresolved outcome.
5. **How do you gate an agent-authored PR?**

   Require appropriate checks and human/code-owner review using a ruleset or
   branch protection. The workflow and `CODEOWNERS` file alone are not gates.
6. **What makes a multi-agent handoff useful?**

   Include the task, scope, current commit, evidence, decisions, remaining work,
   and constraints; isolate parallel writes and reconcile conflicting results.

## Further reading

- [Microsoft Learn course](https://learn.microsoft.com/en-us/training/courses/gh-600t00#course-syllabus)
  and [official GH-600 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600)
- [Community GH-600 study guide](https://gist.github.com/naim149/a8aa41c7468685b7d984822c38863aae#file-gh-600-public-study-guide-md)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot)
- [GitHub Actions security hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
  and [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub code security](https://docs.github.com/en/code-security)
