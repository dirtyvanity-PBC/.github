# dirtyvanity-PBC

This organization holds the personal open-source effort of [@dirtyvanity](https://github.com/dirtyvanity), done on
personal time and equipment. It is not a company: none has been formed, and the name only looks ahead to a small one
that may be formed later. Most repositories here are private: software for the owner's own home and devices. The
public part is fixes contributed to open-source projects, mostly SQL Server, .NET and PowerShell tooling.

**What has merged:** the list, with what each fix changed for users, is on
[the @dirtyvanity profile](https://github.com/dirtyvanity). Every pull request, misses included, is on the
[public track record](https://dirtyvanity-pbc.github.io/oss-contributions/).

## How the work is made

AI agents (currently Anthropic's Claude and Google's Gemini) write the fixes under the account owner's direction,
and the pull requests are submitted from the @dirtyvanity account. Each one says so, because maintainers should know what they are reviewing.
Every pull request has to pass the same gates before it opens:

- **The project allows it.** Each project's contributing rules and AI policy are followed, and projects that don't
  accept agent-written work are left alone.
- **A maintainer wants it.** Reported bugs and requested features a maintainer has confirmed. No typo fixes, no
  drive-by refactors, no issues filed just to carry a pull request.
- **It is small and proven.** One focused change, reproduced first, with a test that fails without the fix and the
  project's own CI commands run as written.
- **It is reviewed.** A separate AI review reads the diff before it opens. The account owner reviews the work and
  answers for everything sent from the account.

If one of these pull requests wastes your time, say so on the pull request. It will be withdrawn rather than argued.

## Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for maintainer replies, reviews, merges and failing checks on the upstream pull requests, so no maintainer
  is left waiting. It reads only public data.
