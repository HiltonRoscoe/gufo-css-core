# gUFO-CSS Core Modules

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/css#`. Turtle prefix `css`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Cascading Style Sheets Level 2 Revision 1 (CSS 2.1), W3C Recommendation 07 June 2011, edited in place 12 April 2016 and 07 December 2021. The pinned chapters are the live HTML of `https://www.w3.org/TR/2011/REC-CSS2-20110607/`. Four of those chapters were ISO-8859-1 on the wire (`about.html`, `changes.html`, `generate.html`, `selector.html`) and are stored as UTF-8 so the gate can read them. The character sequence is the ISO-8859-1 text.

This ontology also axiomatizes three family Recommendations in the same namespace: CSS Color Module Level 3 (18 January 2022), CSS Writing Modes Level 3 (10 December 2019), and Media Queries (19 June 2012). The errata page amends the 7 June 2011 Recommendation. Dated drafts in the family are pinned and recorded. The editor draft `https://drafts.csswg.org/css3-mediaqueries/` returned HTTP 404 on 3 December 2026 and is cited, not pinned. The 12 May 1998 and 11 April 2008 CSS 2 Recommendations are citations, not a second pinned tree.

The gate re-extracts each `.html` file under `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `css:specQuote` is declared and unused.

Behavioral sentences are Camille text under `eventb/`. The registry `eventb/behavior-coverage.ttl` imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and is not loaded by this gate. A machine introduces its own state for a cascade result or a box scheme. It does not name a class from an ontology this module does not import. Specificity components in the cascade development are zero, one, and two; a greater count is recorded. Rodin saves are not source. The `eventb` workflow translates the Camille text, and its Rodin job discharges the proofs.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned chapters and family modules
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl empty spine A-box
ontology/language.ttl          domain module
ontology/language-abox.ttl     domain examples
ontology/alignment.ttl         markup:alignsWith only. Not loaded by the gate
ontology/references.ttl        citation records. Not loaded by the gate
ontology/clauses.ttl           clause manifest
ontology/coverage.ttl          one Coverage- entry per leaf
docs/clause-map.md             edition, reference rows, and phases
cq/foundational-cq.ttl         competency questions the gate executes
eventb/                        Camille developments and behavior-coverage.ttl
```

The spine does not import `gufo-dom`, `gufo-selectors`, or any other wave-10 repository. Those rows are citations.
