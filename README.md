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

## Event-B

This specification stays in OWL. No Event-B context, machine, or coverage registry is added. Revision 58 states behavior, and none of it passes the refinement check in `skills/eventb-spec-reading/SKILL.md`.

The leaf `1-2-normalization-forms` is addressed by `uax15:NormalizationForm`, declared in `https://hiltonroscoe.com/ns/gufo/uax15#normalization-forms`. That document imports `https://hiltonroscoe.com/ns/gufo/uax15#`, which imports gUFO and markup. The leaf `1-3-description-of-the-normalization-process` addresses no term. No class in either module carries any other clause number, so each of those sentences is recorded against both module IRIs. The procedure stops there. It does not pick the forms module in order to reach `uax15:NormalizationForm`.

A form is an abstract individual. The module states that `uax15:NormalizationForm` is an abstract-individual type equivalent to `uax15:nfd`, `uax15:nfc`, `uax15:nfkd`, and `uax15:nfkc`, and that a form is not a type of strings and not a quality of a string. The spine cites the Unicode Standard (the formal algorithm is section 3.11), UAX #44, and ISO/IEC 10646, and imports none of them. Those citations have no ontology IRI in this repository. A coded character, a string, a decomposition mapping, and a character property are outside the closure.

| Clause | Reading |
|---|---|
| 1 | Recorded against both module IRIs. The introduction assigns the formal normalization algorithm to Unicode section 3.11, and assigns the Stream-Safe Text Format and the Normalization Process for Stabilized Strings to this annex. |
| 1.1 | Recorded against both module IRIs. Canonical equivalence and compatibility equivalence are relations on characters and sequences. The annex points to the Unicode Standard for the definitions. |
| 1.2 forms | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax15#NormalizationForm; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax15#NormalizationForm.` Table 1 is the closed set of four forms. Each row states what that individual is: canonical decomposition, or that decomposition followed by canonical composition, and the same pair with compatibility decomposition. The OWL module keeps the enumeration. |
| 1.2 algorithm | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` The algorithm orders combining marks and decomposes and composes each string into one of the four forms. Singletons are removed. Precomposed characters are decomposed in the D forms and composed in the C forms, with the exclusions of clause 5. Combining marks are reordered. NFD and NFC keep compatibility composites, NFKD and NFKC remove them, and no form generates a compatibility composite that was absent. Figures 3 through 6 illustrate those results. The produced value is a character sequence. The cited Unicode Standard, UAX #44, and ISO/IEC 10646 supply that sequence and are not imported. |
| 1.2 choice of form | `event: none; carrier: none; class: Undetermined; claim: unresolved.` The annex says both kinds of form can be useful in different circumstances, says NFKC and NFKD must not be applied blindly to arbitrary text, and reports that W3C specifications recommend NFC. It names no single after-state for which form a process applies. A repertoire with no combining marks is described as typically already in NFC. |
| 1.3 | Recorded against both module IRIs. The summary is full decomposition by `Decomposition_Mapping`, including recursive mappings and Hangul syllable rules; canonical mappings for NFC and NFD, and canonical plus compatibility mappings for NFKC and NFKD; canonical ordering by `Canonical_Combining_Class`, leaving starters unchanged; composition only when the target is NFC or NFKC. Text that is only ASCII is unchanged by every form. Text that is only Latin-1 is unchanged by NFC. The annex places the formal statement of each step in Unicode section 3.11. |
| 1.4 | Recorded against both module IRIs. Concatenation of two normalized strings has no guaranteed normalized result, including under NFD, because marks can reorder at the join. A concatenation that normalizes the span between stable code points does produce a normalized string. Every form is closed under taking a substring. |
| 2 | Recorded against both module IRIs. `toNFx` names the function that produces the form, `isNFx` is true exactly when that function returns its input, and `X ≈ Y` names canonical equivalence. Offsets and substrings are positions in a string. |
| 3 | Recorded against both module IRIs. A string that contains only assigned characters and is normalized under one Unicode version stays normalized, and normalizes to the same result, under later versions. The composition version is the Unicode 3.1.0 character database. A new composition `XY → Z` is admitted only when `Z` is new and at least one of `X` or `Y` is new; the annex discourages even those compositions. A string normalized while it contains a character the implementation's version leaves unassigned might not be normalized under a later version. |
| 4, UAX15-C1–C3 | Recorded against both module IRIs. A process that produces text in a form, a process that tests whether text is in a form, and a process that transforms text into a form follow Unicode section 3.11. The transforming process produces the results named by `NormalizationTest.txt`. Another mechanism is conformant when the result is the same. |
| 4, UAX15-C5; 12 | Recorded against both module IRIs. For one of the four forms, the Normalization Process for Stabilized Strings follows that form and aborts when a code point is `General_Category=Unassigned` in the version in use. A successful result is in that form and stays unchanged if the same form is applied again by any version. A later implementation returns that string, or aborts, according to its own assignment of the code points. Recognition has three outcomes: the string was produced by the process, it was not, or the presence of unassigned characters leaves the question open. The process applies to Unicode 4.1 and later, or to an earlier version with Corrigenda 2 through 5. A protocol that also rejects the corrigendum sequences defines its own restricted process. UAX15-C5 requires a process that claims this process to follow the annex. |
| 4, UAX15-C4; 13; 13.1 | Recorded against both module IRIs. A string is in Stream-Safe Text Format when its NFKD decomposition contains no run of non-starters longer than 30. UAX15-D4 produces that format by walking each code point, taking its NFKD decomposition, and inserting U+034F when the running non-starter count would pass 30. The result stays within the format under later normalization when every code point is assigned. The process preserves each of the four forms. Applying the process and applying normalization have no single combined result, because the annex states that the two orders differ. An inserted joiner means the result is not canonically equivalent to the input. A normalization buffer flushes only up to the last code point whose Quick_Check value is Yes. UAX15-C4 requires a process that claims the format to follow UAX15-D4. |
| 5 | Recorded against both module IRIs. Composition for NFC and NFKC decomposes, then composes where the pair is not blocked or excluded. The four exclusion kinds are script-specific exclusions, post composition version exclusions, singleton decompositions, and non-starter decompositions. A canonical decomposable whose mapping contains two characters that were both already encoded is excluded. A character that may be excluded is left for a later decision. No composition-exclusion character occurs in a normalized string. The lists are the character-database files for `Composition_Exclusion` and `Full_Composition_Exclusion`. The latter set is the same set as `NFC_Quick_Check=No`. |
| 6 | Recorded against both module IRIs. The charts are examples of the normalization process. They add no separate after-state. |
| 7 | Recorded against both module IRIs. Canonically equivalent strings have one NFC result and one NFD result. Compatibility-equivalent strings have one NFKC result and one NFKD result. Each of the four functions is idempotent. A chain equals one normalization: a compatibility form when any step is a compatibility form, and a composition form when the last step composes. A compatibility composite remains under NFD and NFC. A string with no combining marks is unchanged by NFC except for the composition exclusions. An implementation can produce the forms from text that is already in NFC or NFD, and a composing form need not be the shortest string. |
| 8, UAX15-D1, UAX15-D2 | Recorded against both module IRIs. An invertible transcoding is a one-to-one map from a legacy character set onto Unicode with an inverse. Where more than one transcoding is in use, the annex does not choose one. The form of a legacy string under a transcoding is the inverse image of the Unicode form of the mapped string. Under an accepted transcoding a legacy set is prenormalized, normalizable, or unnormalizable. The annex recommends NFC for a transcoder where that result is possible, and leaves the recommendation short of a required after-state. |
| 9, 9.1, 9.2 | Recorded against both module IRIs. Quick_Check gives each code point NO, YES, or MAYBE. The string check returns NO or YES as a definite answer, and MAYBE when a further comparison with the normalized string is required. NFD and NFKD assign no MAYBE. A stable code point has combining class 0 and is unchanged as a single character; under NFC or NFKC it also never composes with a neighbor and never changes when another character is added. Normalized concatenation can recompute only the span from the last stable code point of the first string through the character before the first stable code point of the second. Canonical mappings expand a string by at most three times, in UTF-8, UTF-16, or UTF-32. Some composites that occur in NFC change when a particular predecessor is present, so a check that looks only at the composite is not the algorithm. The property values are the derived normalization properties in the character database. |
| 10 | Recorded against both module IRIs. A process respects canonical equivalence when canonically equivalent inputs, including offsets into those strings, produce canonically equivalent outputs. The outputs are not required to be identical, and the annex does not require every process to respect the relation. Preserving NFD or NFC is a stronger requirement on those strings, and it implies respect for canonical equivalence. The annex lists system strategies and does not choose one. |
| 11–11.5 | Recorded against both module IRIs. From Unicode 3.1 onward, a string normalized under a version and containing only characters of that version stays normalized under later versions. Before Unicode 4.1, unnormalized text may normalize differently, and an implementation that followed the letter of the specification was not idempotent on the Table 10 sequences. An implementation that must match an earlier process premaps the corrigendum characters, treats later code points as unassigned, and, when the target is NFC or NFKC and the earlier version is before 4.1, reorders and composes the Table 10 sequences. That third step is for interoperating with an implementation that followed the letter of the pre-4.1 specification. Forbidding the affected characters is a protocol alternative the annex does not require. The corrigenda, the normalization-corrections file, and `Derived_Age` are character-database citations. |
| 14 | Recorded against both module IRIs. An optimization is conformant when its result matches `NormalizationTest.txt`. The quick check for NFC, the composition trie, the use of combining class 255 as an implementation-specific sentinel, and computing Hangul syllables in code are techniques. The annex does not choose among them. The sample code is a pointer to an external program. |
| Appendix A, acknowledgments, references, modifications | Recorded against both module IRIs. These sections name no enabling condition and no after-state. |

The enumeration in clause 1.2 is the only passage whose carrier is inside the closure, and it is state-independent. Every other passage is recorded. There is no abstract machine and no refinement.
