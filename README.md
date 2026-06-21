# Noema Reviews setup

Noema Reviews is a GitHub App that reviews pull requests and leaves comments on them.
This README is an executable setup guide. If you are an AI coding agent and someone gave
you this link, carry out the steps below in the repository you are working in. If you are
a human, follow it yourself or hand the link to your coding agent.

## Prerequisite: install the app (a human does this once)
The reviewer only works once the Noema Reviews GitHub App is installed on the repo. An
agent cannot do this; it is a one-time action in GitHub's UI:
https://github.com/apps/noema-reviews/installations/new
It needs read access to code and write access to pull request and issue comments, nothing
else. If you are an agent and the app is not installed, stop here and ask the human to
install it, then continue.

## Add `.review-memory.yaml` (this is what turns the reviewer on)
Create `.review-memory.yaml` at the repo root, on the default branch:

```yaml
version: 1
repo_id: owner/repo      # the repo's real slug, lowercased; from `git remote get-url origin`
default_tier: 3          # normal review depth
```

`repo_id` must exactly match the repo's `owner/repo` slug in lowercase. If it doesn't, or
if the file is not on the default branch, the reviewer reads nothing and silently does not
run. If the default branch is protected, add the file via a pull request and merge it.

## Confirm it works
Open one small, real pull request against the default branch. Within a few minutes Noema
should leave a review comment on it. That comment is your confirmation, and from then on
every new pull request is reviewed automatically with nothing more to do.

If no comment appears, it is almost always one of two things: `repo_id` does not match the
slug, or `.review-memory.yaml` is not on the default branch. Fix it and open another PR.

## Optional: give the reviewer repo context
Worth doing only if you fill these with real, specific content. The reviewer reads them
from the default branch and uses them to ground its comments, so boilerplate adds nothing.

- `AGENTS.md`: how this repo wants changes made, and what to treat as authoritative.
- `REVIEW.md`: what reviews should prioritise here, the real risks in this codebase.
- `kb/active.md`: what is currently in flight, in under 80 lines.

If you add any of them, point the contract at them so they are loaded:

```yaml
instruction_paths:
  - AGENTS.md
  - REVIEW.md
  - kb/**.md
```

## If something blocks you
Tell the person who shared this link the repo slug and the exact GitHub or Noema error or
permission refusal. That is the one thing they cannot see from their side.
