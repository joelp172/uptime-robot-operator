# CLAUDE.md

## Code comments

Default to writing no inline comments. Add one only when the why is non-obvious — a hidden constraint, a workaround for a specific bug or provider quirk, an invariant a reader would otherwise miss. If removing the comment wouldn't confuse a future reader, don't write it.

* Don't restate what the code already says (`# create the bucket` above a `google_storage_bucket` resource is noise).
* Don't reference the current task, ticket, or callers in the comment itself (`# added for PLATFORM-XXXX`, `# used by ops/prod/...`) — that belongs in the commit message or PR description and rots as the codebase moves.
* Do leave a short comment when a value or argument exists for a reason the next reader can't infer from the code (e.g. "must match the value in the Atlantis Helm chart" or "GCS only allows ≤ 63 chars here").
* The same no-ticket-ref rule applies to resource `description = "…"` attributes — they surface in the GCP console as operator-facing metadata and rot the same way as code comments. Reference Jira keys in commit messages and PR descriptions, not in resource definitions.
* Prefer one line. If a comment needs a paragraph, the content almost certainly belongs in the commit message, the PR, or `docs/*`.

Existing comments are load-bearing until proven otherwise. Don't drop one while editing or reformatting nearby code; if a change makes a comment inaccurate, update it rather than deleting it, and say so in the commit body.

For larger documentation work — READMEs, runbooks, `docs/*` pages, module interface docs — use the `technical-documentation` skill rather than hand-rolling structure.

## Git workflow — agents open pull requests

Agents may create a branch, commit to it, push it and open a pull request. A
human reviews and merges every pull request.

When a change is ready:

1. Start from an up-to-date `main` and create a branch named
   `<JIRA-KEY>-<slug>`, for example `PLATFORM-3992-short-description`. If the
   checkout is on another branch, or has uncommitted changes that are not
   yours, stop and ask the operator.
2. Run `pre-commit run -a` (or `--files <paths>`) and fix any findings.
3. Stage only the files of this change (`git add <paths>`, not
   `git add -A`), and commit with a conventional-commit message:

   ```bash
   git commit -m "$(cat <<'EOF'
   <type>(<scope>): <subject line under 72 chars>

   <body — wrap at ~72 chars, reference the Jira key, explain the why>

   EOF
   )"
   ```

   Rules for the message:
   - Use a single-quoted heredoc terminator (`<<'EOF'`) so `$`, backticks, and
     backslashes in the body are not interpreted by the shell.
   - Keep the subject to one line, imperative mood, ≤72 chars.
   - Reference the Jira key (e.g. `PLATFORM-3992`) in the body.
   - Do not include trailing whitespace on any line.

4. Push the branch: `git push -u origin <branch>`.
5. Open the pull request with `gh pr create --base main`. Use the commit
   subject as the title. In the body, say what changed, why, what you checked
   (the commands and their results), and the Jira key. Give the operator the
   link.

Agents must never:

- commit to `main` or push to it;
- merge, approve or enable auto-merge on a pull request;
- force-push a branch that someone else pushed to (use
  `git push --force-with-lease` only on your own pull request branch);
- skip hooks or signing (`--no-verify`, `--no-gpg-sign`);
- add AI attribution to a commit or a pull request: no `Co-Authored-By:`
  trailer for an AI tool, and no "Generated with" line;
- delete a remote branch or tag.

## What belongs in the commit body

The body carries the reasoning that must not live in the code. It is the reason the comment rules above can stay strict — anything cut from a comment for being narrative belongs here.

* Why the change, and why this shape rather than the obvious alternative.
* Deliberate deviations from repo or org convention, named as deliberate, so a reviewer doesn't "fix" them back.
* What was verified: the command run and its result. Never claim a plan, a hook, or a check passed without having run it.
* For lint or config changes, which findings were fixed versus suppressed, and why each.
* Pre-existing failures the change does not address, so they aren't mistaken for regressions.
