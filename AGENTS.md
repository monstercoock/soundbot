# Agent instructions

## Communication and scope

- Reply in Russian unless the user requests another language. Write agent instructions in English.
- For research, design, or review requests, stay read-only unless the user asks for edits or a deliverable.
- For implementation requests, complete and verify the change. Ask only when a missing decision materially affects the result, cost, or safety.
- When the user requests approval before implementation, stop after presenting the proposal.

## Engineering judgment

- **Think before coding.** Inspect the relevant code, nearby tests, and existing changes. Identify the expected behavior and how to verify it before editing.
- **YAGNI.** Implement only what the current task requires. Defer speculative features, configuration, and abstractions until a concrete need arises.
- **Root cause first.** Trace failures to their cause and fix it where it originates. If only a workaround is feasible, explain its limits and what remains unresolved.
- **Independent judgment.** Evaluate proposals against the evidence. Flag technical risks, explain the trade-offs, and recommend a better option when warranted. Revisit decisions when new evidence appears.

## Editing

- Preserve unrelated work, including uncommitted changes.
- Follow local conventions and reuse existing tools. Keep the diff focused on the requested behavior. Avoid unrelated formatting, and dependency upgrades.
- Keep credentials and personal data out of source files, logs, test fixtures, and chat. Use synthetic examples.
- Get explicit authorization before introducing paid services, deploying, or sending messages to real users. Use local test doubles for external side effects.

## Verification and handoff

- Discover commands from the repository's documentation, manifests, and CI. Do not invent commands for tools that are not configured.
- For bug fixes, reproduce the failure and add a regression test when feasible. For behavior changes, test the expected result and relevant failure paths.
- Run focused checks first, then the applicable formatting, lint, build, and test checks. Review the final diff for unintended changes.
- Report the outcome, checks actually run, and any remaining limitations. If a check was blocked, name the blocker and what remains unverified.
