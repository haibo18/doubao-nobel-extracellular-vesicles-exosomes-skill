# Extracellular vesicles (exosomes) as intercellular communication carriers

- Date: 2026-12-06 14:08 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

Extracellular vesicles (EVs) are a heterogeneous group of cell-derived, lipid-bilayer-delimited membrane particles released into the extracellular space. They include endosome-derived exosomes and ectosomes / microvesicles shed from the plasma membrane. Long regarded as cellular debris or metabolic waste, they are now recognized as a distinct mode of intercellular communication that shuttles proteins, lipids and nucleic acids (mRNA, miRNA, other RNA fragments and DNA) between cells.

Milestones recorded in public reviews and primary papers (see References):

- In 1946, Chargaff and West reported that ultracentrifugation pellets from plasma possessed procoagulant activity; in 1967 Wolf observed particles called “platelet dust” in plasma by electron microscopy.
- In 1983, Harding et al. (Stahl laboratory) and Pan & Johnstone, using the sheep reticulocyte maturation model, observed that the transferrin receptor was released together with vesicles from multivesicular bodies (MVBs); in 1987 Johnstone et al. named these vesicles exosomes.
- In 1996, Raposo et al. found that EVs secreted by human and mouse B lymphocytes carry MHC-II molecules and can initiate MHC-II-restricted T-cell responses, establishing the signaling function of EVs.
- In 2007, Valadi, Ekström, Bossios, Lötvall et al., in Nature Cell Biology 9:654–659, showed that mast-cell exosomes carry mRNA and miRNA that function in recipient cells after uptake, introducing the “exosomal shuttle RNA” concept.
- The International Society for Extracellular Vesicles (ISEV) MISEV 2018 / 2023 guidelines use EV as the generic term; because biogenesis is often hard to trace, they recommend operational classification by size (sEV <200 nm, lEV >200 nm) and biochemical composition rather than relying on historical labels such as “exosome”.

A distinction should be noted: the 2013 Nobel Prize in Physiology or Medicine (Rothman, Schekman, Südhof) recognized the regulatory machinery of intracellular vesicle trafficking. This topic focuses on EV-mediated intercellular communication, which is a different category.

## Proposition

The core open question is under what conditions EVs released by a donor cell are selectively taken up by a specific recipient cell, and their cargo (proteins, lipids, nucleic acids) persists there and produces a reproducible phenotypic regulation. The causal role of this communication in physiological homeostasis and in disease (immune regulation, the tumor microenvironment, neuro-humoral signaling, tissue repair) still needs to be established quantitatively and reproducibly.

The formal statement is the open goal in Topic.lean (currently a True placeholder, without a strict mathematical characterization).

## Expected Contribution

- Theory: clarify the molecular pathways of EV biogenesis, cargo sorting, targeting, uptake and cargo release, and distinguish functional communication from passive shedding or preparation contamination.
- Translation: liquid biopsy (EVs in blood, urine and other bodily fluids as disease biomarkers), cell-free therapy (engineered EVs delivering proteins, nucleic acids or small molecules), regenerative medicine and drug-carrier design.

## Limits and Risks

- Strength of evidence: EV isolation and characterization (ultracentrifugation, density gradients, filtration, PEG precipitation, chromatography; NTA, DLS, electron microscopy, marker proteins) are not yet fully standardized. Preparations obtained by different methods differ substantially in purity and composition, and some early functional claims may be confounded by co-isolated lipoproteins or protein aggregates.
- Open disputes: the causal link and dose–effect relationship between EV-associated RNA and changes detected in recipient cells are not yet closed in many studies; batch effects, donor-to-donor variation and storage conditions affect reproducibility.
- Terminology and provenance: endosome-derived and plasma-membrane-derived particles are often hard to distinguish experimentally; MISEV advises caution with the narrow “exosome” label.
- Clinical stage: most EV diagnostic and therapeutic applications remain preclinical or early-stage; efficacy, safety, scalable production and quality control still need validation.

## References

1. Couch Y. et al., A brief history of nearly EV-erything — The rise and rise of extracellular vesicles, Journal of Extracellular Vesicles, 2021. https://isevjournals.onlinelibrary.wiley.com/doi/10.1002/jev2.12144
2. Exosomal circular RNAs: Biogenesis, effect, and application in cardiovascular diseases, PMC9395648 (history: Pan & Johnstone 1983; Johnstone 1987; Raposo 1996; Valadi 2007). https://pmc.ncbi.nlm.nih.gov/articles/PMC9395648/
3. Characterizing Extracellular Vesicles and Their Diverse RNA Contents, PMC7379748 (fifty-year landmarks; Raposo 1996 MHC-II; RNA transfer by Valadi / Ratajczak / Skog). https://pmc.ncbi.nlm.nih.gov/articles/PMC7379748/
4. Extracellular miRNAs: From Biomarkers to Mediators of Physiology and Disease, Cell Metabolism, 2019 (source for Valadi et al., 2007, Nat. Cell Biol. 9:654–659). https://www.cell.com/cell-metabolism/fulltext/S1550-4131(19)30384-5
5. van Niel G., D’Angelo G., Raposo G., Shedding light on the cell biology of extracellular vesicles, Nature Reviews Molecular Cell Biology 19:213–228, 2018. https://www.nature.com/articles/nrm.2017.125/
6. Critical Review of the Evolution of Extracellular Vesicles’ Knowledge: From 1946 to Today, PMC8232679 (MISEV 2018 terminology and characterization guidelines). https://pmc.ncbi.nlm.nih.gov/articles/PMC8232679/
7. The role of exosomes in immunopathology and potential therapeutic implications, PMC12398553 (MISEV2023 sEV / lEV classification; boundary with the 2013 intracellular-vesicle-trafficking Nobel Prize). https://pmc.ncbi.nlm.nih.gov/articles/PMC12398553/

## Repository Structure

- README.md: Chinese summary (this repository’s primary Chinese document).
- README.en.md: English summary aligned section by section with the Chinese README.
- Topic.lean: Lean 4 open-problem stub.
- lakefile.toml: Lake project configuration; lean_lib named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifests.
- CHANGELOG.md: bilingual version history.

## Honesty Note

- “Award contender” is a selection judgement based on public research heat, influence and milestone progress; it is not a prize prediction and does not represent original research produced by this repository.
- The cloud runtime has no Lean toolchain and no Mathlib cache; passing lake build is not guaranteed. The sorry in Topic.lean marks an open goal and does not mean a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

Apache-2.0 License.
