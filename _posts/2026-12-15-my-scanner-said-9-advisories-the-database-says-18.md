---
title: "My scanner said 9 advisories. The database says 18."
description: "Both of my scanners check versions against an advisory list bundled with the tool, dated November 11. I expected the five-week-old lists to be stale. They weren't: nothing new had been published. One of them was incomplete instead: it left out 11 older high and critical LiteLLM advisories, so an old gateway was reported with half its known vulnerabilities. An 'as of' date tells you how fresh a list is, not what it covers."
kind: note
research: true
status: review
tags: [Vulnerability management, LiteLLM, Audit evidence, Completeness]
evidence:
  hash: ai-gateway-audit
  label: "ai-gateway-audit's bundled advisory list, compared with the GitHub Advisory Database for litellm"
  url: https://github.com/Mihirajmera/ai-gateway-audit/blob/main/ai_gateway_audit/advisories.yaml
figures:
  - {n: "0", label: "new advisories in either list's scope since the Nov 11 snapshot", tone: green}
  - {n: "11 of 26", label: "high and critical LiteLLM advisories missing from my tool's list", tone: red}
  - {n: "9 vs 18", label: "advisories reported for LiteLLM 1.30.0: my tool vs the database", tone: red}
diagram:
  type: flow
  caption: "two questions to ask of any vulnerability list a scanner checks against"
  steps:
    - {id: FRESH, label: "How current?", sub: "as_of date, refreshed on a schedule", test: "0 missed since Nov 11", state: pass}
    - {id: COMPLETE, label: "What does it cover?", sub: "every advisory in scope, or a curated subset", test: "11 of 26 missing", state: fail}
    - {id: VERDICT, label: Verdict, sub: "vulnerable or not, and the upgrade target", test: unchanged, state: pass}
    - {id: COUNT, label: Count, sub: "how many, and how many critical", test: "9 vs 18", state: fail}
tools: [ai-gateway-audit, agent-access-review]
image: /assets/img/posts/my-scanner-said-9-advisories-the-database-says-18.png
---

Two of my tools check software versions against a list of known vulnerabilities. [agent-access-review](https://github.com/Mihirajmera/agent-access-review) checks MCP server packages (AAR-14). [ai-gateway-audit](https://github.com/Mihirajmera/ai-gateway-audit) checks the LiteLLM release in a gateway's container image (GWA-11). Both lists ship inside the tool, so a scan never touches the network and the same inputs always give the same report. Both are dated: `as_of: 2026-11-11`.

Five weeks later, I went to find out what that design had cost me. I expected stale lists. I found something else.

{% include figures.html items=page.figures %}

## Test 1: is the list out of date?

agent-access-review has a script that rebuilds its list from [OSV](https://osv.dev). I ran it on a throwaway copy. The only line that changed was the date: 12 advisories across 7 packages, the same as on November 11.

For LiteLLM, I pulled every advisory for the `litellm` package from the GitHub Advisory Database. There are 45, and the newest was published on October 27. Nothing new since the snapshot.

So freshness cost nothing this time. That's luck, not design: five critical LiteLLM advisories were published between March and August this year. But it wasn't the problem.

## Test 2: does the list cover what it says?

The file's header says it holds "high and critical LiteLLM advisories from the GitHub Advisory Database". The database has 27 high or critical advisories for `litellm`. One is marked as a duplicate, which leaves 26. My list has 15.

The 11 it leaves out were all published in 2024 and early 2025: remote code execution through `eval`, server-side template injection, SSRF, an API key leaking into a log file, and others. All of them were fixed by version 1.61.15. My list simply stops before them.

Here's what that does to a scan, counting the advisories each version falls inside:

| LiteLLM version | My tool reports | The database has |
|---|---:|---:|
| 1.30.0 | 9 (3 critical) | 18 (5 critical) |
| 1.40.0 | 9 (3 critical) | 16 (4 critical) |
| 1.55.0 | 9 (3 critical) | 11 (3 critical) |
| 1.70.0 and later | same | same |

The finding for a 1.30.0 gateway says it is "affected by 9 high or critical advisories (3 critical) known as of 2026-11-11". All 18 were known by then. The sentence is precise and wrong.

## What didn't break

The verdict holds. Every version the missing advisories affect is also inside a newer advisory's range, so an old gateway is still flagged. The recommended upgrade holds too: I checked 1.100.4, the release the tool recommends, against all 26 ranges in the database, and none of them includes it.

That's why nobody would notice. The scanner gives the right answer to "is this vulnerable?" and the wrong answer to "how badly?", and the second number is the one that ends up in a risk rating.

## The question to ask of any scanner's list

Vulnerability evidence usually comes with a date: "known as of", "database updated", "feed version". That answers how fresh the list is. It doesn't say what the list covers.

For scanner output you're relying on, ask both:

1. **How current is the list, and who refreshes it?** A date and a schedule.
2. **What is the list supposed to contain, and how was that checked?** "All high and critical advisories for package X in database Y" is a population you can test. "The ones we added" isn't.

Auditors ask the second question of every report they use as evidence: is the population complete? It applies just as much when the report comes from a scanner.

## What I'm changing

agent-access-review already builds its list from OSV with a script, and that list matched. ai-gateway-audit's list was written by hand, and it didn't. The fix is to generate it the same way, from the database, with a test that fails if the count of high and critical advisories in scope doesn't match. That's on my list.

## Try it

```bash
gh api -X GET advisories -f ecosystem=pip -f affects=litellm -f per_page=100 \
  -q '.[] | select(.severity == "high" or .severity == "critical") | .ghsa_id' | wc -l
```

Then count the entries in [`advisories.yaml`](https://github.com/Mihirajmera/ai-gateway-audit/blob/main/ai_gateway_audit/advisories.yaml). The difference is the 11 (and one duplicate).
