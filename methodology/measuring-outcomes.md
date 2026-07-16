# Measuring Outcomes

How to baseline, track, and report the efficiency and quality gains from agentic engineering.

## Why measurement matters

Without a pre-pilot baseline, efficiency claims are anecdote. The framework's value — and its credibility with clients and leadership — depends on credible, comparable numbers across pilots.

## Baseline (before the pilot starts)

Collect these numbers from the last 2–3 sprints before the pilot kicks off. Use the project management tool, git history, and CI reports.

| Metric | Source | Notes |
|--------|--------|-------|
| Developer headcount on delivery | Estimation tool |  |
| Features delivered per sprint | Project management tool | Define "feature" consistently |
| Average time from ticket created → PR merged | Git + PM tool | Exclude blocked time if possible |
| Average PR cycle time (open → merged) | GitHub/GitLab analytics | |
| Defect escape rate (bugs in prod per release) | Bug tracker | |
| Test coverage % | CI pipeline | Unit + integration |

## During the pilot

Track the same metrics for every sprint. Add:

| Metric | How |
|--------|-----|
| Time spent in each method step | Self-reported or timer tooling |
| Number of review passes before merge | Count `/review` invocations per PR |
| Rework rate (features reopened after "done") | PM tool |
| Engineer satisfaction (1–5) | Fortnightly 2-question pulse |

## Reporting format

At the end of each pilot, produce a one-page summary:

```
Pilot: <name>
Duration: <weeks>
Team size before / after: <N> → <N>

Efficiency
  Features per sprint:     before X  →  after Y  (Z% change)
  Time to PR merge:        before X  →  after Y
  Dev time per feature:    before X  →  after Y

Quality
  Defect escape rate:      before X  →  after Y
  Test coverage:           before X  →  after Y
  PR review passes (avg):  X

Team
  Engineer satisfaction:   X / 5
  Coaches produced:        N
```

## Common pitfalls

**Measuring the wrong thing.** Lines of code, commits per day, and tokens consumed are vanity metrics. Measure outcomes: features shipped, defects escaped, time to value.

**No baseline.** If you didn't measure before, you cannot claim a percentage improvement. Reconstruct from git history and the PM tool if needed — but acknowledge the reconstruction.

**Attributing all gains to AI.** The monorepo, the cross-functional engineers, and the methodology all contribute. Report "agentic engineering approach" not "the AI".

**Cherry-picking features.** Measure all features in the pilot period, not just the ones that went well.
