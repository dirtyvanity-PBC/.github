# dirtyvanity PBC

dirtyvanity ([@dirtyvanity](https://github.com/dirtyvanity)) is a public benefit corporation. Most of what we
build is private: software for our own home and devices. The public part is fixes we contribute to open-source
projects we don't own.

**What we've merged:** the list, with what each fix changed for users, is on
[the @dirtyvanity profile](https://github.com/dirtyvanity). Every pull request, misses included, is on our
[public track record](https://dirtyvanity-pbc.github.io/oss-contributions/).

## How the work is made

These contributions are built with Claude agents (Anthropic's Claude), working under the account owner's direction and
submitted from the @dirtyvanity account. We say so because maintainers should know what they are reviewing. Every pull request has to pass
the same gates before it opens:

- **The project allows it.** We follow each project's contributing rules and AI policy, and stay away from projects
  that don't accept agent-written work.
- **A maintainer wants it.** Reported bugs and requested features a maintainer has confirmed. No typo fixes, no
  drive-by refactors, no issues filed just to carry a pull request.
- **It is small and proven.** One focused change, reproduced first, with a test that fails without the fix and the
  project's own CI commands run as written.
- **A second review checks it.** A separate AI review reads the diff before it opens. The account owner oversees the work and
  answers for everything sent from it.

If one of our pull requests wastes your time, tell us on the pull request. We would rather withdraw it than argue.

## Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for maintainer replies, reviews, merges and failing checks on our upstream pull requests, so nobody waits
  on us. It reads only public data.
