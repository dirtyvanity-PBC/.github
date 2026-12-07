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
- **It is proven.** The bug is reproduced first. The fix comes with a test that fails without it, and the project's
  full test suite is compared against an unchanged baseline.
- **It is reviewed twice.** A second, independent Claude review reads the diff before it opens, and John answers for
  everything sent in his name.

If one of our pull requests wastes your time, tell us on the pull request. We would rather withdraw it than argue.

## Merged upstream

Only pull requests that the upstream maintainers merged, newest first.

<!-- merged-prs:start -->
| Merged | Project | Pull request | What it fixes |
|---|---|---|---|
| 2026-12-06 | Kia UVO / Hyundai Bluelink (Home Assistant) | [#2160](https://github.com/Hyundai-Kia-Connect/kia_uvo/pull/2160) | The 30-day energy consumption sensor can now be shown in mi/kWh, km/kWh or kWh/100km. |
| 2026-12-06 | EF Core Power Tools | [#3580](https://github.com/ErikEJ/EFCorePowerTools/pull/3580) | Reverse engineering a PostgreSQL database can now map pgvector `vector` columns, with a new opt-in option. |
| 2026-12-06 | EF Core Power Tools | [#3582](https://github.com/ErikEJ/EFCorePowerTools/pull/3582) | Reverse engineering SQL Server 2012 and 2014 databases no longer fails with "Invalid column name 'temporal_type'". |
| 2026-12-06 | dbatools | [#10907](https://github.com/dataplat/dbatools/pull/10907) | `Write-DbaDbTableData` no longer prints a stray `-1` or fails at the end after writing to a temp table. |
| 2026-12-06 | dbatools | [#10905](https://github.com/dataplat/dbatools/pull/10905) | `Remove-DbaAgentJob` no longer prints a stray `-1` next to each removed job. |
| 2026-12-02 | Pester | [#3093](https://github.com/pester/Pester/pull/3093) | `New-MockObject` properties now survive being expanded through `Select-Object`. |
<!-- merged-prs:end -->

Everything we have open or merged upstream is public:
[all pull requests](https://github.com/search?q=is%3Apr+author%3Adirtyvanity+-user%3Adirtyvanity+-org%3Adirtyvanity-PBC&type=pullrequests).

## Public repositories

- [reply-watch](https://github.com/dirtyvanity-PBC/reply-watch): a GitHub Actions workflow that checks every 15
  minutes for maintainer replies, reviews, merges and failing checks on our upstream pull requests, so nobody waits
  on us. It reads only public data.
