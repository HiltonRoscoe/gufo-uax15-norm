# gUFO-Unicode Normalization Forms

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax15#`. Turtle prefix `uax15`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Unicode Standard Annex #15, Unicode Normalization Forms, revision 58, dated 2026-08-12, part of Unicode 18.0.0. The pinned copy is `references/tr15-58.html`. The undated latest URL is not the pin.

The spine also cites the Unicode Standard, Version 18.0.0 (the formal algorithm is section 3.11), UAX #44 for that version's character database, and ISO/IEC 10646. ISO/IEC 10646 has no local text. None of those three is imported.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use-rules audit, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/normalization-forms-cq.ttl` are the question list. A negative is an inconsistency probe. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uax15:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr15-58.html          pinned UAX #15 revision 58
ontology/foundational.ttl        Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   citation individuals for the pin and the cited works
ontology/normalization-forms.ttl Phase 2. Four normalization forms, closed enumeration
ontology/normalization-forms-abox.ttl  no further individual; the fifth form is a probe
ontology/clauses.ttl             two leaves
ontology/coverage.ttl            one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv          requirement rows from that extraction
cq/                              competency-question catalogs the gate executes
docs/clause-map.md               clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/ontologize-spec/
ci/gate.ps1
```

The four normalization forms are abstract individuals of one class. The character-by-character algorithm is recorded: it needs the Unicode character database, and ISO/IEC 10646 has no local text. Modules of this specification import the spine. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
