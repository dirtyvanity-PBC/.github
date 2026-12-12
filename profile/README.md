# dirtyvanity.

Small, tested fixes for open-source software people depend on. AI agents (currently Anthropic's Claude and
Google's Gemini) find the cause, write the fix and its test, and draft replies to reviewers. A person directs the
work and answers for every pull request, and each one says what part AI played.

[Overview](https://dirtyvanity-pbc.github.io/oss-contributions/) · [Contributions](https://dirtyvanity-pbc.github.io/oss-contributions/contributions/) · [Journal](https://dirtyvanity-pbc.github.io/oss-contributions/blog/) · [Method](https://dirtyvanity-pbc.github.io/oss-contributions/method/)

### Four gates before a pull request opens

1. **The project allows it.** Its contributing rules and AI policy are followed. Projects that don't accept
   agent-written work are left alone.
2. **A maintainer wants it.** A bug or feature a maintainer has confirmed. No typo fixes, no drive-by refactors, no
   issues filed just to carry a pull request.
3. **It is small and proven.** One focused change, reproduced first, with a test that fails without it and the
   project's own CI steps run as written.
4. **It is reviewed.** A second AI reads every diff before it opens, and a person answers for everything sent.

If one of these pull requests wastes your time, say so on the pull request, and it will be withdrawn rather than
argued.

### Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for replies, reviews, merges and failing checks on the open pull requests, so no maintainer is left
  waiting. It reads only public data.

<sub>A personal effort on personal time and equipment, not a company: none has been formed. Pull requests are
submitted from [@dirtyvanity](https://github.com/dirtyvanity). Most repositories here are private software for the
owner's own home and devices.</sub>
