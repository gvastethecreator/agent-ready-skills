---
name: agent-ready-this
description: "Repository agent readiness. Use to audit or improve coding-agent guidance, project workflows, and justified runtime interfaces."
compatibility: "Optional assessment helpers require Python 3.11+ and the standard library. Git adds repository evidence; network access is needed to verify changing standards."
metadata:
  author: Cristian
  version: "0.3.0-plan"
---

# Agent Ready This

Can a fresh contributor make one change and tell whether it worked?

## One package or a small repo

Stay in this file. Skip the assessment pipeline, templates, questionnaires and generated reports. Start at the target directory. Check the instructions that apply there, the documented entry point, the manifest or task runner, and the check itself. Follow imports only to resolve a discrepancy.

Pick a real first change. Trace its shortest verification from a clean checkout:

1. Compare the documented directory, tool version and install command with the lockfile, CI and actual script. Expand aliases and check what the command selects. A green exit with zero cases, a global tool or a stale build can hide a broken first run.
2. Follow the check into setup and teardown. Identify required permissions, ports, generated files, external writes and any assumption about the developer's machine. If the normal workflow touches real data, exercise an existing pure function with one synthetic success and one rejection instead. Give the exact invocation. Never run a destructive workflow to verify its instructions.
3. Run the smallest allowed check from the documented directory. Confirm the intended case ran and name its success signal. If blocked or limited to static review, give the exact command, expected evidence and unverified boundary.

Show the first failing step and the smallest correction. Keep one source for each command. Put repeatable automation in the existing runner, human setup in the README, and only non-obvious working constraints and verification shortcuts in the nearest applicable guidance. Preserve manual edits. Don't create an agent file just to repeat the README.

Audit or assess by default. Plan means proposed edits and acceptance checks. Apply-baseline or an explicit fix request means make the authorized changes. Validate against the requested behavior. For refresh, check [ownership](references/managed-files-policy.md) before replacing generated content. Report the patch, evidence and remaining limits. Ask only when a missing decision changes the work.

## Larger scopes

- For a large or multi-package inventory, use the [optional assessment CLI](references/assessment-cli.md) with a fresh output directory outside the skill. Treat detected scripts and files as leads. Verify each material claim as above. The CLI cannot apply changes or turn answers into final recommendations.
- For interface selection, use the [decision matrix](references/decision-matrix.md) only when a concrete consumer needs a capability the existing workflow lacks.
- For apply-runtime, check the [security model](references/security-model.md) and current protocol. Reuse the product operation and its authorization, confirmation, retry and cancellation rules. Prove discovery, an allowed call, relevant rejection and cleanup with the intended consumer. Publishing and external writes need separate authority.
