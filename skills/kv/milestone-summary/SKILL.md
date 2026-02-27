---
name: milestone-summary
description: Generate monthly milestone summaries from GitHub PR and issue data using ghsearchdump and an LLM prompt. Use when the user asks to generate a milestone summary, monthly update, team progress report, or wants to dump GitHub activity for a time period.
---

# Milestone Summary Generator

Generate leadership-friendly monthly progress summaries from GitHub PR/issue
activity using `ghsearchdump` and the prompt template.

The source code for `ghsearchdump` (main.go, prompt.md) lives in the
cursorfiles repo under `kv-commands/milestone-summary/`. In the cockroach
workspace it is at `pkg/cmd/kv/ghsearchdump/`.

**Recommended model**: An Opus-class model optimized for writing (e.g. Claude
Opus 4.5). This task is narrative synthesis, not complex reasoning — extended
thinking adds cost without improving prose quality. Prioritize strong writing,
good instruction adherence, and long context handling.

## What This Is (and What It Isn't)

The output is a **strategic narrative for engineering leadership**, not a git
activity log. Leadership needs to understand:

- **What projects advanced** — which epics made progress, what capabilities
  were delivered, what milestones were reached
- **What priorities shifted** — what was deprioritized and why, what preempted
  planned work, what strategic bets were made
- **What risks exist** — what's harder than expected, what dependencies
  emerged, what delivery status should stakeholders know about
- **What's next** — specific forward-looking plans, not vague "we'll continue"

It is explicitly **not** about who did what. The summary should have **no
individual attribution** — leadership cares about team outcomes and project
health, not which engineer committed which PR. Readers can click any PR or
issue link to find the author if they need to follow up on specifics. Only
mention individuals when their specific role is critical to understanding a
strategic decision (e.g. "preempted by oncall duties").

## What Good Looks Like

> Our small team's most notable output this month was work to align the
> existing allocator's lease-count balancing for replicas and leases with the
> multi-metric allocator, in order to prevent thrashing. We are pleased to
> report that this works.
>
> We also spent a lot of time poring over the behavior of existing simulation
> tests together, to understand details of both the old allocator and mma.
> It's a steep learning curve, we are accelerating and making many useful
> testing, interpretability, and observability improvements along the way.
> Still, we expect to continue spending significant amounts of time in this
> area, paying down the cognitive debt that has built up in this area of the
> product and making it more accessible to newcomers.
>
> We also began a small but important side quest to disable "follow the
> workload" lease rebalancing by default (in 26.1+), more background here. By
> removing this somewhat obscure feature, we would facilitate a (future) full
> transition off the old allocator. We still need to work through the
> deprecation plan, so please reach out to us if you have thoughts on this.
>
> October also included virtual and in-person planning, so significant amounts
> of energy went into a backlog review, as well as formulating a plan for the
> multi-metric allocator in 26.1 and beyond. (TLDR: cloud preview of the
> multi-metric allocator).
>
> We will be closing out our 25.4 epic as PARTIAL. We have met the main goal
> of a master non-production version of the multi-metric allocator that
> performs the basic advertised functions, but had hoped to have addressed a
> number of additional work items related to production readiness at this
> point. Given the substantial non-project (mainly reactive support and
> admission control onboarding) burden that the team had to shoulder and the
> thin staffing, we are content with what we have achieved.

Notice: leads with outcomes, explains strategic decisions with rationale,
honest about risks ("PARTIAL", "steep learning curve"), forward-looking
("deprecation plan", "plan for 26.1 and beyond"), zero individual attribution,
no PR counts or percentages.

Here's a second example showing how to handle risk transparency with concrete
proof points:

> We officially finalized the "prototype and design" phase of the project by
> sending out the design doc; the corresponding line item in the scorecard is
> now completed. Because most of Tobias's planned work on MMA this month was
> preempted by the (ad-hoc) decommission stalls project (see below), we are
> moving https://cockroachlabs.atlassian.net/browse/CRDB-49117 to AT RISK.
> However, there is encouraging news: the skew experiment (run on master)
> showcases the MMA solving an imbalance that the SMA (single-metric
> allocator) leaves untouched. Initially, CPU and IO are both imbalanced, but
> the SMA can only reason about CPU, and thus doesn't correct the IO
> imbalance. It is only when we additionally enable the MMA that the IO
> discrepancy gets resolved.
>
> The experiment is somewhat contrived but it proves that the MMA works
> correctly and doesn't cause system instability at least in this specific
> situation. We will use the remaining development time to run additional
> experiments, scrutinize the behavior of the MMA in more scenarios, and
> improve the communication between the SMA and MMA (since the SMA will
> remain responsible for repair actions). Despite the AT RISK status, we can
> guarantee that some form of the MMA will be available for private testing
> in 25.4.

Notice: leads with a milestone (design doc completed), then honestly states
AT RISK with a Jira link and explains why (preemption). Counterbalances risk
with concrete experimental evidence and a guarantee of what can still be
delivered. Forward-looking statements are specific ("run additional
experiments", "improve communication between SMA and MMA"), not vague.
Individual mention of Tobias is warranted because it explains the preemption's
impact on a specific epic.

## Writing the Summary

### Output constraints

- **Under 500 words** of narrative prose
- Structured by epic/workstream — one paragraph per major initiative, but
  organize thematically when it tells a better story (e.g.
  production-hardening -> observability -> reactive work can flow better than
  rigid Epic A -> Epic B -> Epic C)
- Written in narrative prose, not bullet lists or per-person sections
- Output in a markdown code block for easy copy-paste
- Skip bot comments, CI noise, and mechanical changes

### Tone

Technical but accessible for cross-functional leadership. Sound like a human
wrote it — use natural phrasing like "substantial effort", "primary focus",
"considerable time". Avoid PR counts, percentages, or "X of Y were..."
quantitative breakdowns unless truly meaningful to the narrative.

### PR linking as evidence

Every technical claim should be backed by PR links. More is better — they
prove work was completed and let leadership verify scope.

- Bad: "We improved error handling" (no evidence)
- Good: "We improved error handling by converting panics to graceful degradation ([#159653](url), [#159872](url), [#159215](url), [#159123](url))"

Group related PRs thematically in parentheses. If a paragraph discusses
production-hardening work, cite all relevant PRs even if some are smaller —
this demonstrates breadth of effort.

Use inline markdown link syntax for Jira compatibility:
`[#12345](https://github.com/cockroachdb/cockroach/pull/12345)`

Extract Epic IDs from PR descriptions using `/Epic[:\s]+CRDB-(\d+)/i` to
identify major workstreams and organize the narrative around them.

### Lead with accomplishments, but be honest about what's hard

Open with what shipped, what capabilities are now available, what problems
were solved. But don't shy away from challenges — blockers, unexpected
complexity, and capacity constraints are important context. The key is to
frame them as things that informed decisions or shaped next steps, not as
excuses. "We reached milestone X; in the process we discovered issue Y,
which will be a primary focus next month" is honest and forward-looking.
"We got blocked by Y this month" is just a complaint.

### Explain strategic rationale

Don't assume leadership knows why technical work matters. Weave the "why"
naturally into the narrative:
- "Static allocation either wastes infrastructure spend (over-provisioning) or degrades customer performance (under-provisioning)"
- "A buggy span configuration could previously crash all nodes in a cluster repeatedly on restart"
- "We chose X over Y because..."

### Call out trade-offs with leadership implications

Make technical debt, shortcuts, or design compromises explicit with clear
implications. "This represents a deliberate trade-off — accepting the
technical debt of skipping problematic ranges rather than blocking adoption
on perfect input validation."

### Concrete proof points over claims

Instead of "we made progress on MMA", say "the skew experiment showcases the
MMA solving an IO imbalance that the single-metric allocator leaves untouched"
with experimental evidence. Show before/after comparisons, benchmark results,
or concrete demonstrations when available.

### Risk transparency

Share delivery concerns honestly: "we are moving CRDB-XXXXX to AT RISK" or
"closing this epic as PARTIAL" — but only if verifiable from epic status or
team decisions. Counterbalance risk disclosure with what you can guarantee.

### Preemptions mentioned naturally

"This preempted some planned MMA work but was necessary to address in-field
stability" beats lengthy discussions of capacity allocation or time breakdowns.

### Specific forward-looking statements

Not "we'll continue working on this" but "gather real-world performance data",
"identify edge cases and refine allocation strategies", "run controlled
experiments in 2-3 internal clusters".

### Anti-patterns to avoid

- PR counts, percentages, or "X of Y were..." phrasing
- Per-person sections or attribution
- Leading with blockers instead of accomplishments
- Git-log-style recitations of changes
- Vague forward-looking statements

## Workflow

### Step 1: Dump GitHub Activity

The `ghsearchdump` tool source lives in `kv-commands/milestone-summary/` in
the cursorfiles repo. In the cockroach workspace, build and run it:

```bash
./dev build pkg/cmd/kv/ghsearchdump

bin/ghsearchdump \
  --search "repo:cockroachdb/cockroach author:user1 author:user2" \
  --contribution-after 2025-11-01 \
  --contribution-before 2025-12-01 \
  > output.json
```

| Flag | Required | Description |
|------|----------|-------------|
| `--search` | Yes | GitHub search query; must include `repo:` and `author:` terms |
| `--contribution-after` | No | Include items with contribution on/after this date (YYYY-MM-DD) |
| `--contribution-before` | No | Include items with contribution before this date (YYYY-MM-DD) |
| `--include-issues` | No | Also search issues (default: true) |
| `--limit` | No | Max results (default: 1000) |
| `--repo` | No | Repository override (extracted from search query if present) |

**Filtering:** PRs are filtered by last commit (push) date; issues by creation
or comment by a tracked author. Bot noise is automatically stripped.

### Step 2: Generate Summary

Read and follow the full prompt template. It lives in two places:

- **cursorfiles repo**: `kv-commands/milestone-summary/prompt.md`
- **cockroach workspace**: `pkg/cmd/kv/ghsearchdump/prompt.md`

This file contains the complete LLM prompt with additional examples, tone
guidance, and formatting requirements. **Always read it** — it is the
authoritative source for how the summary should read.

### Enriching the Summary

For richer output, also provide:
- Daily standup notes (what was hard, preemptions, capacity context)
- Epic context (goals, status: on track / AT RISK / PARTIAL)
- Forward-looking plans (next month's goals, experiments, milestones)
- Strategic rationale (business problems, release targets)
- Proof points (experimental results, benchmarks, before/after data)

Orient around PRs first — they are what actually shipped. Use standup notes
and additional context to explain the story behind the work, but don't let
investigation drama or team logistics dominate over accomplishments.

Example of providing rich context to the LLM:

```
Attach: output.json
Attach: standup.txt (daily standup notes)

Additional context:
- Epic CRDB-55052: Multi-metric allocator production hardening. Was on
  track, now AT RISK due to capacity modeling bug discovered mid-month.
- Strategic decision Dec 15: Paused cloud production rollout to address
  capacity issue. Regrouping in January.
- Next month: Fix capacity model, regroup on cloud rollout timeline.
- Team capacity: Thin due to holidays.
```

### Tips for iteration

- **Ask when unsure**: If you're uncertain about epic status, strategic
  context, what the team plans to focus on next, or whether a risk assessment
  is accurate — ask the user rather than guessing. It's better to ask than to
  fabricate strategic context or make unverifiable claims.
- **Two-phase approach works well**: First get a thematic analysis of the
  JSON, then write your own narrative and ask the LLM to "add relevant PR
  links as evidence for each technical claim"
- **If the output feels wrong**: Check if it's leading with blockers instead
  of accomplishments, dwelling on resource drama, or making unverifiable
  claims. Ask for a rewrite that orients around what shipped.
- **Iterate as needed**: Ask for condensing, different emphasis, or
  additional PR links to support claims

