---
title: "My OSCAL passed validation and pointed at nothing"
description: "Four of my audit tools write OSCAL assessment results, and the READMEs say GRC tools can import them. All five sample files parse cleanly in compliance-trestle. They still name an assessment plan of \"#\", use control IDs with no catalog behind them, and two of them reference components that are defined nowhere. Schema-valid is not the same as importable."
kind: note
research: true
status: review
tags: [OSCAL, Audit evidence, GRC engineering, Compliance as code]
evidence:
  hash: agent-access-review
  label: "the OSCAL sample output of all four tools, and the two scripts used to check it"
  url: https://github.com/Mihirajmera/agent-access-review/tree/main/sample-output/oscal
figures:
  - {n: "5 of 5", label: "sample files that parse cleanly in compliance-trestle's assessment-results model", tone: green}
  - {n: "\"#\"", label: "the assessment plan every one of them imports", tone: red}
  - {n: "7", label: "subject UUIDs, across two tools, that match nothing in the file", tone: amber}
diagram:
  type: flow
  caption: "what an importer has to resolve in an OSCAL assessment result, and what my tools give it"
  steps:
    - {id: SCHEMA, label: Structure, sub: "required fields present, types right", test: "5 of 5 parse", state: pass}
    - {id: IMPORT-AP, label: Assessment plan, sub: "which system, scope and catalog", test: "href is #", state: fail}
    - {id: CONTROL, label: Control IDs, sub: "ac-2 from which catalog?", test: no catalog named, state: warn}
    - {id: SUBJECT, label: Subjects, sub: "the component each observation is about", test: "7 UUIDs undefined", state: fail}
tools: [agent-access-review, ai-gateway-audit, agent-flight-recorder, llm-redteam-evidence]
image: /assets/img/posts/my-oscal-passed-validation-and-pointed-at-nothing.png
---

Every tool I've built for auditing AI systems writes OSCAL, NIST's machine-readable format for assessment results. Two of the READMEs say that's "so GRC tools can import findings automatically", and one of them calls the output "ready for any OSCAL-aware GRC platform". I had never tested that claim with anyone else's code, so today I did.

{% include figures.html items=page.figures %}

## Test 1: does it parse?

[compliance-trestle](https://github.com/oscal-compass/compliance-trestle) is an open-source OSCAL toolkit with typed models for every OSCAL document. I loaded the committed sample output of all four tools into its assessment-results model (trestle 5.2.2):

```
OK   ai-gateway-audit/sample-output/oscal/assessment-results.json
OK   agent-flight-recorder/sample-output/evidence/oscal/assessment-results.json
OK   agent-access-review/sample-output/oscal/assessment-results.json
OK   llm-redteam-evidence/sample-output/v1/oscal/assessment-results.json
OK   llm-redteam-evidence/sample-output/v2/oscal/assessment-results.json
```

Five for five. If the question is "is it valid OSCAL?", the answer is yes, and that's where I would have stopped a month ago.

## Test 2: does it point at anything?

An OSCAL assessment result isn't meant to stand alone. It imports an assessment plan, which names the system and its security plan, which names the control baseline, which comes from a catalog. That chain is what lets a GRC platform put a finding against `ac-2` on the right system's AC-2 record. So I checked every reference in each file:

```
import-ap: {'href': '#'}          all four tools
back-matter resources: 0          all four tools
dangling subject-uuid refs: 2     ai-gateway-audit
dangling subject-uuid refs: 5     agent-access-review
```

Three problems, in order of how much they'd hurt an import.

**The assessment plan is `#`.** `import-ap` is a required field, and all four tools fill it with a link to nothing. The schema is satisfied, but the file never says which system was assessed or what was in scope. An importer has to guess, or a person has to tell it.

**The control IDs have no catalog.** Findings target `ac-2`, `au-3.3` and `ia-5.7`. Those match the IDs in NIST's SP 800-53 Rev. 5 catalog, but nothing in the file says so. The red-team tool is worse: its findings target `rt-01` to `rt-10`, its own controls, which aren't defined in any OSCAL document at all. The mapping to 800-53 and the OWASP Top 10 for LLMs lives only in properties.

**The subjects don't exist.** Each observation in the gateway and access-review output says what it's about, by UUID: "Configuration audit of insecure", "Access review of Customer Support Copilot". Those UUIDs are supposed to resolve to a component, either in the result's own `local-definitions` or in the imported plan. There are no local definitions, and the plan is `#`. Seven references, across two tools, that point at nothing. The flight recorder avoids this only because its observation has no subject at all.

None of this fails a schema check, because a schema checks shape. Whether a reference resolves is a question about the content.

## Why this matters past my repos

If you're receiving OSCAL from a vendor, a scanner or an internal team, "it validates" is the first test, not the last. Ask three more questions:

1. **What does `import-ap` point to, and can you open it?** If it's `#` or a path on someone's laptop, the result isn't tied to a system.
2. **Which catalog do the control IDs come from?** `ac-2` in an 800-53 Rev. 4 baseline and a Rev. 5 one aren't the same control text.
3. **Does every UUID reference resolve?** Subjects, related observations and parties should all land on something defined in this file or one it imports.

The same check applies to OSCAL you produce. A file that parses and points at nothing just moves the manual work from the auditor's spreadsheet into someone's import mapping.

## What I'm changing

The subjects are the easy fix: each tool already knows the component it reviewed, so it can write a `local-definitions` entry for it in the same file. For the plan, the honest option is to write a small assessment plan next to the results, naming the catalog and what was in scope, and point `import-ap` at it. Both are on my list for all four tools, and I'll rerun the same two checks when they ship.

## Try it

```bash
pip install compliance-trestle
git clone https://github.com/Mihirajmera/agent-access-review && cd agent-access-review
python -c "
import json
from trestle.oscal.assessment_results import AssessmentResults
d = json.load(open('sample-output/oscal/assessment-results.json'))['assessment-results']
AssessmentResults.parse_obj(d)
print('parses; import-ap =', d['import-ap'])"
```

It prints `parses; import-ap = {'href': '#'}`. Both halves of that line are true.
