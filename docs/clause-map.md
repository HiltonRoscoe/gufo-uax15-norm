# Clause-to-phase map

Unicode Standard Annex #15, Unicode Normalization Forms, revision 58, dated 2026-08-12, part of Unicode 18.0.0. The pinned copy is `references/tr15-58.html` (`https://www.unicode.org/reports/tr15/tr15-58.html`). The undated latest URL `https://www.unicode.org/reports/tr15/` is not the pin.

No corrigendum of this revision is pinned. Revision 57 is an earlier edition and is not imported.

## How this ontology refers to others

The queue edge is markup. The spine imports gUFO and markup only.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | gUFO 1.0.0 | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice. |
| markup | the middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. The queue edge. Publication, formal language, constraint, violation, amends, and alignsWith stay there. |
| UAX #15 | revision 58, 2026-08-12, Unicode 18.0.0 | this ontology | The pin. "Latest" is not a dated edition. |
| The Unicode Standard | Version 18.0.0. The formal normalization algorithm is section 3.11 | none | T4. Citation in the spine A-box. Not an import. |
| UAX #44 | the character-database annex for Unicode 18.0.0 | none | T4. Citation. The algorithm reads that database. Not an import. |
| ISO/IEC 10646 | no local text | none | T4. Citation. Not an import. No character class is declared here. |
| W3C Charmod | mentioned as other specifications' recommendation of NFC | not a queue edge | Not incorporated. Not an import. |

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class. |
| P2 | `ontology/normalization-forms.ttl` | `1-2-normalization-forms` encoded. `1-3-description-of-the-normalization-process` recorded. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- `1-2-normalization-forms` is section 1.2 of the pinned HTML. The four forms are one class of abstract individuals, closed by enumeration.
- `1-3-description-of-the-normalization-process` is section 1.3. The character-by-character algorithm is recorded. The rationale names the Unicode character database and ISO/IEC 10646, which has no local text.
- Other sections of the annex are not leaves of this claim.
- Status is `encoded` or `recorded` for the two leaves above.
- `recorded` needs `nonAxiomatizationRationale`. The rationale names the missing character data. It does not use a boilerplate sentence.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML file there. `ontology/extracted-manifest.txt` is that extraction. `ontology/provisions.tsv` is the requirement rows. This HTML has no uppercase RFC 2119 requirement word, so the provisions table is empty.
- Competency questions live in `cq/`. A negative is `cq:form` `inconsistency`. An expected count of 0 does not pass.

## Type / token

A normalization form is an abstract individual, not a type of strings and not a quality of a string. The four individuals are NFD, NFC, NFKD, and NFKC. The class is equivalent to that enumeration. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

The annex that states the forms is an individual of `markup:NormativePublication` in the host role. It is not a new publication kind. The normalization algorithm is not an event class in this ontology, because the walk over the character tables is recorded rather than axiomatized.
