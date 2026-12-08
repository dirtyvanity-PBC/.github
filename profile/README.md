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
| Pull request | What it fixes |
|---|---|
| [gitea #40688](https://github.com/go-gitea/gitea/pull/40688) | Avoid quadratic label count checks in repo stats |
| [myPyllant #173](https://github.com/signalkraft/myPyllant/pull/173) | Send holiday and cooling dates in UTC |
| [SqlServerDsc #2501](https://github.com/dsccommunity/SqlServerDsc/pull/2501) | SqlSetup detects Replication when its state reads 2 |
| [myPyllant #172](https://github.com/signalkraft/myPyllant/pull/172) | Unknown Vaillant system types no longer crash loading |
| [SqlServerDsc #2499](https://github.com/dsccommunity/SqlServerDsc/pull/2499) | SqlSetup skips Analysis Services when not wanted |
| [dbt-sqlserver #940](https://github.com/dbt-msft/dbt-sqlserver/pull/940) | Give hard_deletes new_record markers a unique dbt_scd_id |
| [pylint #11936](https://github.com/pylint-dev/pylint/pull/11936) | Speed up the spelling checker |
| [dbatools #10910](https://github.com/dataplat/dbatools/pull/10910) | Removes agent jobs with Unicode names safely |
| [dbatools #10913](https://github.com/dataplat/dbatools/pull/10913) | Finds similar tables with Unicode names |
| [bazel-lib #1322](https://github.com/bazel-contrib/bazel-lib/pull/1322) | Source-file updaters work from any directory |
| [Kia UVO #2160](https://github.com/Hyundai-Kia-Connect/kia_uvo/pull/2160) | Energy sensor can show mi/kWh and other units |
| [EF Core Power Tools #3580](https://github.com/ErikEJ/EFCorePowerTools/pull/3580) | Maps pgvector columns from PostgreSQL |
| [EF Core Power Tools #3582](https://github.com/ErikEJ/EFCorePowerTools/pull/3582) | Works with SQL Server 2012 and 2014 again |
| [dbatools #10907](https://github.com/dataplat/dbatools/pull/10907) | No stray -1 when writing to temp tables |
| [dbatools #10905](https://github.com/dataplat/dbatools/pull/10905) | No stray -1 when removing agent jobs |
| [Pester #3093](https://github.com/pester/Pester/pull/3093) | Mock properties survive Select-Object |
<!-- merged-prs:end -->

Everything we have open or merged upstream is public:
[all pull requests](https://github.com/search?q=is%3Apr+author%3Adirtyvanity+-user%3Adirtyvanity+-org%3Adirtyvanity-PBC&type=pullrequests).

## Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for maintainer replies, reviews, merges and failing checks on our upstream pull requests, so nobody waits
  on us. It reads only public data.
