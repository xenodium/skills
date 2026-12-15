---
name: stage-succinct-commit-message
description: 'This skill should be used when the user invokes "/stage-succinct-commit-message" to stage the related local changes and draft a succinct commit message for them, following the repository''s existing commit style.'
tools: Bash
disable-model-invocation: true
---

# Stage related changes and draft a commit message

Stage the local changes that belong together as one commit, then draft a succinct commit message for them that matches the style of the repository's existing commits.

## Steps

1. Survey the local changes:
   - Staged: `git diff --cached`.
   - Unstaged: `git diff`.
   - Untracked: `git status --porcelain`, reading any new files that may belong to the change.
   - If there are no changes, inform the user and stop.
2. Decide what belongs to the commit:
   - If something is already staged, treat it as the user's chosen change. Only add unstaged changes or untracked files that clearly belong to it (e.g. the test or docs for the staged code).
   - Otherwise, group the changes by purpose. If they form one coherent change, take all of them. If they split into unrelated changes, take the most substantial group and leave the rest unstaged.
   - If it's genuinely unclear which changes go together, ask the user before staging anything.
3. Stage it:
   - Stage whole files with `git add -- <path>...`. Never use `git add -A`, `git add .` or `git commit -a`.
   - If a file mixes related and unrelated changes, stage only the related hunks: write them as a patch (e.g. from `git diff -- <path>`, keeping only those hunks) and apply it with `git apply --cached`. Don't use `git add -p`, as it's interactive.
   - Verify with `git diff --cached --stat`.
4. Learn the existing style from recent history: `git log --format='%B---' -30` (raw messages, so blank lines between subject and body are preserved). Note:
   - Subject length, capitalisation and trailing punctuation.
   - Mood and tense (e.g. "Adds /foo", "Adding foo", "Fix foo").
   - Prefixes or conventions (e.g. `feat:`, component names, issue references like `#123`).
   - Whether bodies are used, and how long they typically are.
5. Draft the message for the staged changes only (`git diff --cached`).

## Rules

- Never stage files that likely contain secrets (e.g. `.env`, credentials, private keys), or junk such as `.DS_Store`, build output or editor backups.
- Never unstage what the user already staged, and never commit, stash, discard or modify files.
- Match the existing style above any generic convention, except for the blank line rule below.
- Keep it succinct: a single subject line unless the repository regularly uses bodies and the change genuinely needs one.
- Describe how things work now, not how they used to. State the new behaviour (e.g. "Reuse the foreground color for /gnuplot plots"), not the old one or the transition from it (e.g. avoid "Previously X, now Y" or "No longer does X").
- When including a body, always separate it from the subject line with exactly one blank line, even if the history doesn't appear to.
- Add why only if it's not obvious. Don't list files or restate the diff.
- Don't add trailers (e.g. `Co-Authored-By`) unless the existing history uses them.
- Output the commit message in a code block. If any changes were left unstaged, follow it with one short line naming them (e.g. "Left unstaged: README.md, scratch.el").
