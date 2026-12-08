# dirtyvanity PBC

dirtyvanity is John's ([@dirtyvanity](https://github.com/dirtyvanity)) public benefit corporation. Most of what we
build is private: software for John's own home and devices. The public part is here: fixes we contribute to
open-source projects we don't own.

## How the work is made

**These contributions are built with Claude agents** (Anthropic's Claude), working under John's direction and
submitted from his account. We say so because maintainers should know what they are reviewing. To earn that review,
every pull request has to pass the same gates before it opens:

- **The project allows it.** We read each project's contributing rules and AI policy first, and stay away from
  projects that don't accept agent-written work.
- **A maintainer wants it.** We fix reported bugs and requested features that a maintainer has confirmed or labeled.
  No typo fixes, no drive-by refactors, no issues filed just to carry a pull request.
- **It is small.** One focused change per pull request, one pull request per issue.
- **It is proven.** The bug is reproduced first, and the fix comes with a test that fails without it. Before it opens,
  the project's own CI commands run as written, on every database or platform the change touches.
- **A second review checks it.** A separate AI review reads the diff before it opens. John oversees the work and
  answers for everything sent in his name.

We don't always meet this bar. Our [public track record](https://dirtyvanity-pbc.github.io/oss-contributions/) lists
every pull request, misses included: changes requested, closed without a merge, and replaced by our own later fix.

If one of our pull requests wastes your time, tell us on the pull request. We would rather withdraw it than argue.

## Merged upstream

Only pull requests that the upstream maintainers merged, newest first.

<!-- merged-prs:start -->
<a href="https://dirtyvanity-pbc.github.io/oss-contributions/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dirtyvanity-pbc.github.io/oss-contributions/lifecycle-dark.svg">
  <img alt="Where each pull request spent its time over the last 5 days: waiting on maintainers, waiting on us, merged" src="https://dirtyvanity-pbc.github.io/oss-contributions/lifecycle-light.svg" width="720">
</picture></a>

| Pull request | What changed |
|---|---|
| [gitea #40688](https://github.com/go-gitea/gitea/pull/40688) | Label count check 36 s to 0.12 s on PostgreSQL |
| [myPyllant #173](https://github.com/signalkraft/myPyllant/pull/173) | Vaillant holidays and cooling start at the right local time |
| [SqlServerDsc #2501](https://github.com/dsccommunity/SqlServerDsc/pull/2501) | SqlSetup sees Replication on failover clusters |
| [myPyllant #172](https://github.com/signalkraft/myPyllant/pull/172) | Unknown Vaillant system types no longer break loading |
| [SqlServerDsc #2499](https://github.com/dsccommunity/SqlServerDsc/pull/2499) | SqlSetup works when unused Analysis Services is stopped |
| [dbt-sqlserver #940](https://github.com/dbt-msft/dbt-sqlserver/pull/940) | Snapshot delete records get their own unique ID |
| [pylint #11936](https://github.com/pylint-dev/pylint/pull/11936) | Spelling checker about 2× faster, same output |
| [dbatools #10910](https://github.com/dataplat/dbatools/pull/10910) | Unicode job names no longer remove the wrong agent job |
| [dbatools #10913](https://github.com/dataplat/dbatools/pull/10913) | Similar-table search no longer misses Unicode names |
| [bazel-lib #1322](https://github.com/bazel-contrib/bazel-lib/pull/1322) | Source-file updaters work from any directory |
| [Kia UVO #2160](https://github.com/Hyundai-Kia-Connect/kia_uvo/pull/2160) | Energy sensor can show mi/kWh and other units |
| [EF Core Power Tools #3580](https://github.com/ErikEJ/EFCorePowerTools/pull/3580) | Scaffolding keeps pgvector columns from PostgreSQL |
| [EF Core Power Tools #3582](https://github.com/ErikEJ/EFCorePowerTools/pull/3582) | Scaffolding works with SQL Server 2012 and 2014 again |
| [dbatools #10907](https://github.com/dataplat/dbatools/pull/10907) | Writing to temp tables no longer outputs -1 or fails |
| [dbatools #10905](https://github.com/dataplat/dbatools/pull/10905) | Removing agent jobs no longer outputs a stray -1 |
| [Pester #3093](https://github.com/pester/Pester/pull/3093) | Mocks keep nested properties through Select-Object |
<!-- merged-prs:end -->

Everything we have open or merged upstream is public:
[all pull requests](https://github.com/search?q=is%3Apr+author%3Adirtyvanity+-user%3Adirtyvanity+-org%3Adirtyvanity-PBC&type=pullrequests).

## Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for maintainer replies, reviews, merges and failing checks on our upstream pull requests, so nobody waits
  on us. It reads only public data.
