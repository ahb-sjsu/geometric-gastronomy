# Corrections to Geometric Gastronomy, 2026-11-29

These repairs were made on 2026-11-29 at the owner's direction ("make the updates and addrress
S1-S7 as you recommend"). They apply, to this volume only, the repairs of the Volume 15 inventory
of 2026-11-28 that do not wait for the planned restructure: the running examples, which are
fictional and were unmarked, and the three disagreeing expectations of flavor's dimensionality.
Nothing was moved to another volume. The rules applied are G1 to G14 of the 2026-11-26 survey
(`DECISIONS.md`) and S1 to S7 of 2026-11-29 (`DECISIONS-S1-S7.md`, both under
`erisml-lib/tools/series-build/`), above all S4 (simulated material presented as evidence for a
claim that stays is marked where it stands).

File names are under `chapters/`. Every edit replaces text inside an existing line, so no line
number changed. No heading, figure line or caption was edited, and nothing under `tools/`,
`figures/` or `.build/`.

**Checks.** `series_check.py`, run before and after the edits (KaTeX from
`erisml-lib/tools/series-build/node_modules`):

- before: **Hard defects: 0** · candidates: 50; katex 1157 snippets parsed, 0 failures; xrefs 372 references checked, 0 dangling.
- after: **Hard defects: 0** · candidates: 50; katex 1157 snippets parsed, 0 failures; xrefs 383 references checked, 0 dangling.

The candidate list is the same before and after (one rare-word suggestion text differs).

## 1. The running examples (S4)

Each chapter opens with a block-quoted "RUNNING EXAMPLE" and returns to it in a "REVISITED" box.
None was marked. Twelve tell invented people and outcomes (the line cook, Priya and Daniel, the
pinch test, the Concord app and its tester, Marcus twice, the sear, the fusion chef, Dev, Daniel's
Soylent week, Dev Anand, the barista). Chapter 4's box narrates the episode that Section 4.1
attributes to Heston Blumenthal and François Benzi, for which the volume cites no source. Chapter
12's box retells the experiment that Section 12.4 reports as "[Empirical.] Morrot, Brochet &
Dubourdieu (2001)", with the same fifty-four tasters. Each example is marked once, at its first
appearance (the opening box), in the form *Geometric AI* uses for its scenario ("*(illustrative
scenario)*"); the REVISITED boxes are second appearances and were left. Where the main text cites
an outcome of an example as if it had been observed, the sentence now says it comes from the
scenario, and "explains" or "is the signature of" became "would explain", "reproduces" or
"illustrates". The examples themselves are kept.

**First appearances (line 8 of each chapter, the box title).**

| file | was | now |
|---|---|---|
| ch01_taste_as_geometry.md:8 | "**RUNNING EXAMPLE — THE LINE COOK'S IMPOSSIBLE SEARCH**" | the same, followed by "*(illustrative scenario. The running example that opens each chapter is a worked example: its people and outcomes are invented unless the chapter cites a source, and it illustrates the chapter's claims without being evidence for them.)*" |
| ch02 to ch03, ch05 to ch11, ch13, ch14, line 8 | "**RUNNING EXAMPLE — THE CILANTRO DIVIDE**", "... THE PINCH TEST", "... THE RECOMMENDER'S MISFIRE", "... MARCUS AND THE OVER-RICH BRAISE", "... THE SEAR", "... SUBSTITUTION NIGHT", "... THE FUSION TASTING", "... CHEF WATSON'S PROPOSAL", "... THE SOYLENT WEEK", "... THE NEAREST PLANT POINT", "... THE COOLING ESPRESSO" | each followed by "*(illustrative scenario)*" |
| ch04_similarity_and_complementarity.md:8 | "**RUNNING EXAMPLE — BLUMENTHAL'S CAVIAR**" | the same, followed by "*(illustrative scenario, built on the episode that Section 4.1 attributes to Heston Blumenthal; this volume cites no source for its details)*" |
| ch12_sensory_integration.md:8 | "**RUNNING EXAMPLE — THE RED-DYED WHITE WINE**" | the same, followed by "*(a retelling of the published study that Section 12.4 cites, Morrot, Brochet and Dubourdieu, 2001)*". This one is not fictional, so it is not called a scenario. |

**Outcomes of the examples cited as evidence.**

| where | was | now |
|---|---|---|
| ch03_the_metric_of_flavor.md:30 (Section 3.1) | "Begin with the pinch test, because it is the cleanest window onto the metric. The cook adds salt in equal increments and perceives nothing, nothing, nothing, then everything." | "... onto the metric. In the illustrative scenario the cook adds salt in equal increments and perceives nothing, nothing, nothing, then everything." |
| ch05_the_pairing_manifold.md:26 (chapter opening) | "Strawberry-plus-tomato has high summand similarity yet sums into the valley of §5.3;" | "In the illustrative scenario, strawberry-plus-tomato has high summand similarity yet sums into the valley of §5.3;" |
| ch05_the_pairing_manifold.md:56 (Section 5.3) | "Strawberry-and-tomato lands exactly there." | "In the illustrative scenario, strawberry-and-tomato lands exactly there; the scenario's tasting is invented, and this volume records no tasting of the pair." |
| ch05_the_pairing_manifold.md:74 (Section 5.4) | "and it explains why blue cheese and honey succeed where strawberry and tomato fail despite sharing no volatiles." | "and it would explain why blue cheese and honey succeed despite sharing no volatiles, where in the illustrative scenario strawberry and tomato fail." |
| ch05_the_pairing_manifold.md:116 (Section 5.6) | "The model now explains the running example as arithmetic rather than a list of scores." | "The model now reproduces the running example's verdicts, which are invented for illustration, as arithmetic rather than a list of scores." |
| ch09_the_eigenvalues_of_a_kitchen.md:64 (Section 9.4) | "And here is the result the running-example chef discovered with her hands." | "And here is what the running-example chef finds with her hands in the illustrative scenario." |
| ch11_the_geometry_of_nutrition.md:78 (Section 11.4) | "**[Empirical.]** Daniel's Wednesday-night refrigerator search is the signature of a specific deficiency" | "**[Empirical.]** Daniel's Wednesday-night refrigerator search, an invented episode, illustrates a specific deficiency". The tag stays for the sensory-specific-satiety work of Barbara Rolls that the paragraph reports. |

Rule: S4 and the brief (simulated or fictional result presented as evidence: mark it where it
stands; "illustrates", not "demonstrates" or "explains"). Checked against: the box texts and every
main-text passage that names an example's people or outcome (Sections 1 to 14 and Appendix A,
scanned for the characters' names, "running example" and the examples' dishes). Passages that use
an example only as an illustration of a mechanism (for instance Section 6.2 "A rich braise ---
Marcus's exactly", Section 8.6 "the question Marcus answered", Section 10.3 "This is the operation
Dev's engine performed", Section 13.3 "the one on Dev Anand's bench", Appendix A's line cook) were
left.

## 2. The three expectations of flavor's dimensionality

**Checked against.** The repository holds no data, notebook, run record or output (`git ls-files`:
the chapters, figures, the build kit, `tools/` and the root documents only), so no run record can
decide between them, and the item says not to choose. The three are worded as expectations since
2026-11-26 (tags "[Expected result; no run is recorded for this volume.]").

One sentence was added at each, the same at all three: "This volume states three different
expectations for the number of principal components that carry most of the variance, and no run is
recorded for any of them: five to ten within a cuisine's recipe corpus (Section 9.2); 10 to 15 for
compound profiles and recipe embeddings, and a 12-dimensional prefix for pairing (Section 10.4);
and four-fifths of the variance within the first few tens of components, with pairing fidelity
saturating at about 20 to 30, for compound profiles (Appendix D, Section D.3)."

- `ch09_the_eigenvalues_of_a_kitchen.md:44` (Section 9.2), after "... captures the large majority
  of cross-recipe flavor variance within a cuisine."
- `ch10_flavor_embeddings.md:82` (Section 10.4), after "... the second convergence the chapter
  predicts."
- `ch18_appendix_d_code.md:299` (Appendix D, Section D.3), after the bold sentence "**The
  prediction is that the effective dimensionality of flavor, measured from the compound side, lands
  in the same 10–30 band ...**".

Each figure was taken from its own passage: Section 9.2 "expected to be on the order of five to
ten"; Section 10.4 "on the order of 10–15 principal components" and "a 12-dimensional prefix should
predict pairing nearly as well as the full vector"; Appendix D.3 "crossing roughly four-fifths
within the first few tens of components" and "additional dolls past m ≈ 20–30". Rule: the brief
for this item (do not choose); G5's practice of saying that figures differ without choosing.

## Still open

1. **Which dimensionality expectation the volume holds (2026-11-26 "Still open" 1).** Unchanged
   in substance: the three passages now name each other. Settled by a run of the Appendix D
   pipeline, or by the author choosing one expectation (and saying whether the three measure the
   same quantity: within-cuisine recipe variance, compound and embedding variance, compound-side
   pairing fidelity).
2. **Section 3.1, line 30.** "This is not a quirk of salt or of soup. It is the oldest quantitative
   law in all of perceptual science" presents the pinch-test leap as Weber–Fechner, while the box
   of Section 3.3 (repaired 2026-11-26, F1) says Fechner predicts the opposite and Stevens' exponent
   above one gives the leap. Derivation: under Section 3.1's df = k dC/C, a fixed pinch ΔC at
   concentration C moves perception by k ln(1 + ΔC/C), which falls as C grows, so equal pinches
   register less and less. Not changed (outside this item); settled by rewording the sentence to
   name Stevens' power law, or by the author.
3. **Unsourced claims inside the boxes.** The Chapter 13 box says the plant burger "you ate last
   year tasted closer to beef than the one from five years before" and that the gap "is shrinking
   along measurable axes"; the Chapter 14 box speaks of "the famous 'drinkable window' that
   competition tasters guard jealously"; the Chapter 4 box's details of the Blumenthal episode
   ("He tries it. It works."; "The dish never goes on the menu in this exact form") have no source
   in the volume. They are now inside marked scenarios. Settled by sources or by the author.
4. **REVISITED boxes.** They present the theory as accounting for the invented outcomes (for
   example Section 10.3's box, "The first plate succeeded because the transport was faithful"). They
   follow a marked first appearance and were left. If the owner wants each REVISITED box marked as
   well, the same "*(illustrative scenario)*" applies to its title line.
5. **The inventory's other rows** for this volume (V15 and UNCLEAR, including the uncited
   "[Empirical.]" passages of Sections 5.5 and 9.5 and the Chapter 10 opening) are outside this
   repair and unchanged.
