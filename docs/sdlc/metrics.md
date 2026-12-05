# Metrics

Start with one leading indicator per stage, taken from the playbook. Collected by hand at first, then by the
`maintain-scan` workflow (Phase 2) from issue and PR timestamps.

| Stage | Leading indicator | How it is measured |
| --- | --- | --- |
| Plan | Time from Plan issue opened to `intent.md` merged | Issue created → PR merged |
| Design | Time from `intent.md` merged to `spec.md` merged | PR merge timestamps |
| Build | First-pass merge rate of agent PRs | PRs merged without a "changes requested" round |
| Test | First-pass CI success for agent-written changes | First CI run on the PR is green |
| Release | Time waiting on the approval gate | `dev` environment approval delay |
| Maintain | Time from drift or scan finding to triaged issue | Finding date → issue labelled |

Also tracked: challenges raised per draft, and how many the human accepted versus rejected. A persona that
never gets challenged back, or whose challenges are always rejected, needs its rules revised.
