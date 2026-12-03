# Clause-to-phase map

Cascading Style Sheets Level 2 Revision 1 (CSS 2.1), W3C Recommendation 07 June 2011, edited in place 12 April 2016 and 07 December 2021.

The pinned chapters are the live HTML of `https://www.w3.org/TR/2011/REC-CSS2-20110607/`. `about.html`, `changes.html`, `generate.html`, and `selector.html` were ISO-8859-1 on the wire and are stored as UTF-8. The character sequence is unchanged. The 12 May 1998 and 11 April 2008 Recommendations are citations, not a second pinned tree, because their heading identifiers collide with CSS 2.1.

In force with that Recommendation:

- The errata page `https://www.w3.org/Style/css2-updates/REC-CSS2-20110607-errata.html`. `css:Css21Errata` amends `css:Css21`.
- CSS Color Module Level 3, W3C Recommendation 18 January 2022.
- CSS Writing Modes Level 3, W3C Recommendation 10 December 2019.
- Media Queries, W3C Recommendation 19 June 2012.

Pinned and recorded, not axiomatized as the tracks edition:

- CSS Display Module Level 3, Candidate Recommendation Draft 5 June 2026.
- CSS Values and Units Module Level 4, Working Draft 12 March 2024.
- CSS Text Module Level 4, Working Draft 14 August 2026.
- CSS Positioned Layout Module Level 3, Working Draft 7 October 2025.
- CSS Cascading and Inheritance Level 4, Candidate Recommendation 13 January 2022.
- CSS Writing Modes Level 4, Candidate Recommendation 30 July 2019.
- CSS Speech Module Level 1, Candidate Recommendation Draft 14 February 2023.
- The css-fonts editor draft at `https://drafts.csswg.org/css-fonts/`, fetched 3 December 2026. It is an undated latest draft.

`https://drafts.csswg.org/css3-mediaqueries/` returned HTTP 404 on 3 December 2026. It is cited in `ontology/references.ttl` and is not pinned. The Media Queries Recommendation is the pinned module.

The `cit:modeledEdition` literal is the CSS 2.1 tracks string. Color 3, Writing Modes 3, and Media Queries are modules of this same ontology, not other ontology documents.

## How this ontology refers to others

The first matching test is the row. These rows are copied into the comments of `ontology/foundational.ttl` and `ontology/language.ttl` before the class axioms. Citation individuals are in `ontology/references.ttl`. That file is not loaded by the gate. Alignment triples are in `ontology/alignment.ttl`. That file is not loaded by the gate. The spine imports gUFO and markup only.

| Construct | Row | Where it is written |
|---|---|---|
| gUFO | Import | Every reasoned module |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith |
| Grove, XDM, functions and operators, serialization | T1, not incorporated. No import | Spine comment |
| CSS 2, 12 May 1998 | T2 citation, modeled by this ontology | `references.ttl` |
| CSS 2.1, 11 April 2008 | T2 citation, modeled by this ontology | `references.ttl` |
| CSS Color 3, Proposed Recommendation 28 October 2010 | T2. The axiomatized color text is the Recommendation of 18 January 2022 | `references.ttl` |
| Media Queries, Candidate Recommendation 27 July 2010 | T2. The axiomatized text is the Recommendation of 19 June 2012 | `references.ttl` |
| ISO 8879:1986(E) | T2. gufo-sgml also models Cor.1:1996 and Cor.2:1999. No import. No SGML element | `references.ttl` |
| XML 1.0 Fifth Edition, 26 November 2008 | T5 related, different identity. This owner axiom is false: an `xml1:Element` is delimited by tags that are not omitted. A CSS styled element may be an HTML 4.01 element. `css:StyledElement` aligns with `xml1:Element`. Not a subclass. No import | `alignment.ttl` |
| RFC 3986, January 2005 | T5 related, different identity. This owner axiom is false: a `uri:URI` matches the URI production, which requires a scheme. A CSS URI value may be a relative reference. `css:UriValue` aligns with `uri:URI`. Not a subclass. This ontology does not declare `uri:URI`. No import | `alignment.ttl` |
| Namespaces in XML 1.0 Third Edition, 8 December 2009 | T4. Editions match and CSS 2.1 has no namespace construct. No import | `references.ttl` |
| DOM Level 3 Core, 7 April 2004 | T4. `gufo-dom` is not on main. No import | `references.ttl` |
| Selectors, Proposed Recommendation 15 December 2009 | T4. `gufo-selectors` is not on main and tracks the Recommendation of 6 November 2018. `css:Selector` is the CSS 2.1 selector. No import | `references.ttl` |
| HTML 4.01, RFC 2119, RFC 2045, RFC 2318, RFC 2616, Unicode 6.0.0 and as updated, UAX #9 (undated latest URL), ISO/IEC 10646-1:2003, CIE 15:2004, ICC.1:2004-10, IEC 61966-2-1:1999, PNG Second Edition, UAAG 1.0, YACC, Flex 2.3.7, CSS3 lists, CSS3 Speech (19 April 2011), MathML 3.0, P3P, BCP 47, SVG 1.1, WCAG 2.0, XHTML 1.0 (undated latest), xml:id | T4 citation | `references.ttl` |
| Display 3, Values 4, Text 4, Position 3, Cascade 4, Writing Modes 4, Speech 1, css-fonts editor draft | Recorded family members. Not imports | `references.ttl` and the coverage rationales |
| css3-mediaqueries editor draft | Citation only. The URL 404'd. Not pinned | `references.ttl` |

A media query is not a CSS 2.1 media type. A writing mode is not the CSS 2.1 direction. A user agent is not the cascade event. Those three are asserted `owl:disjointWith`.

## Phases

| Phase | Module | What the leaves cover |
|---|---|---|
| P1 | `ontology/foundational.ttl` | No domain class. Imports and reference rows |
| P2 | `ontology/language.ttl` | CSS 2.1 chapters: language, statements, selectors, cascade, media types, boxes, formatting, used values, generated content, pages, colors, fonts, text, tables, user agent, aural style, grammar, stacking |
| P3 | `ontology/language.ttl` | Color 3, Writing Modes 3, and Media Queries Recommendations |
| P4 | coverage only | Dated drafts, the fonts editor draft, and the errata entries |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. The extractor section id is the clause number. The same id in two pinned files is one clause. A CSS 2.1 chapter wins when it shares an id with another file. Parents are clauses with `isLeaf false` and have no coverage row.

A section is a leaf when it has no child heading, or its own opening states a requirement (`MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`), or it contains a grammar production. A production is its own leaf. Its clause number is `prod:` plus the file stem, the production id, and the production name, so it does not collide with a section id.

Encoded leaves of a CSS 2.1 chapter are addressed by that chapter's class. Bibliography, index, change-log, and acknowledgement leaves inside an encoded chapter are recorded. Draft leaves are recorded because a draft algorithm is an ordered procedure OWL 2 DL does not state as a class axiom. Erratum leaves are recorded because the corrected wording is the pinned chapter and `css:Css21Errata` amends `css:Css21`.

## Type / token

`css:Property` is a higher-order type that categorizes `css:PropertyValue`. The exemplars `color`, `display`, `position`, `font-size`, and `width` are instances of `css:Property` and subclasses of `css:PropertyValue`. Closed sets are individuals: ten CSS 2.1 media types, three origins, two importances, and `ltr` / `rtl`. `horizontal-tb` is one writing-mode individual. A used value is a quality and carries a reified property value.

## Leaf rules

- Status is `encoded` or `recorded`.
- `recorded` has a non-blank rationale that names the draft, the erratum, or the index, and does not use a boilerplate closure.
- Pin the edition in `references/` before the leaf. `ontology/extracted-manifest.txt` is the extraction. `ontology/provisions.tsv` is the requirement table.
- Competency questions live in `cq/foundational-cq.ttl`. A negative is `cq:form` `inconsistency` or `disjoint`.
