# Extended Family DNA Analysis

A collaborative research project exploring genetic variation, population history, ancestry, and archaic hominin introgression across an extended family.

The project brings together raw genotype data, population reference datasets, genetic coordinates, computational analyses, and individual research reports. Its aim is to investigate shared and distinct genetic patterns while maintaining clear distinctions between measured observations, statistical similarity, and historical interpretation.

---

## 1. Project objectives

The project investigates several complementary areas:

- **Population ancestry:** Comparing individual genetic profiles with modern and ancient reference populations.
- **Population history:** Exploring possible connections to historical migrations and regional population formation.
- **Archaic hominin variation:** Examining Neanderthal- and Denisovan-associated variants using published research catalogues.
- **Family comparisons:** Investigating shared genetic variants and differences between relatives.
- **Genetic research and interpretation:** Reviewing relevant scientific literature and assessing the reliability and limitations of available methods.

Each research area is treated separately. Evidence from one analysis is not automatically used to support conclusions in another.

## 2. Repository structure

```text
Extended-Family-DNA/
│
├── README.md
│
├── data/
│   ├── Minko/
│   ├── Ai/
│   ├── Julian/
│   ├── Stayko/
│   └── Akito/
│
├── reference/
│   ├── Neanderthal/
│   └── Denisovan/
│
├── scripts/
│
├── reports/
│   ├── Minko/
│   ├── Ai/
│   ├── Julian/
│   ├── Stayko/
│   └── Akito/
│
└── documentation/
```

Individual data folders may contain:

- `raw/` — original consumer DNA exports, where sharing is explicitly authorized.
- `G25/` — Global25 coordinates and population comparison files.
- `Archaic_Catalog_Audit/` — Neanderthal and Denisovan catalogue audit results.
- Additional analysis-specific files as needed.

Reference datasets should be kept separate from individual genetic data, with their original publications and provenance documented.

## 3. Participants

The project currently includes five individual research profiles:

| Participant | Research status |
|---|---|
| Minko | Population ancestry and archaic catalogue analysis |
| Ai | Population ancestry and archaic catalogue analysis |
| Julian | Population ancestry, archaic catalogue and family inheritance analysis |
| Stayko | Population ancestry and archaic catalogue analysis |
| Akito | Population ancestry and archaic catalogue analysis |

Participation in the project does not imply that every individual has completed every analysis.

## 4. Archaic hominin catalogue research

One major research component examines variants reported in published Neanderthal and Denisovan research.

The current catalogue audit workflow uses the supplementary variant catalogues from:

**Vespasiani et al. (2022)** — published research and supplementary data concerning archaic hominin-associated genetic variation.

The two catalogues are processed independently:

- Denisovan catalogue: Supplementary Table S2 (`pgen.1010470.s002.txt`).
- Neanderthal catalogue: Supplementary Table S3 (`pgen.1010470.s003.txt`).

The current audit pipeline compares catalogue positions against individual MyHeritage raw DNA exports.

### Reference genome

The audit uses GRCh37 / hg19 genomic coordinates.

### Audit classifications

Each catalogue entry is assigned an observed genotype status:

| Status | Meaning |
|---|---|
| `HETEROZYGOUS_MATCH` | One copy of the catalogue's designated target allele |
| `HOMOZYGOUS_MATCH` | Two copies of the designated target allele |
| `TARGET_ABSENT` | Genotype is available, but the designated target allele is absent |
| `NOT_IN_EXPORT` | The genomic position is not represented in the supplied export |
| `ALLELE_CONFLICT` | Observed genotype contains alleles inconsistent with the catalogue definition |
| `MISSING_OR_INVALID_GENOTYPE` | Genotype cannot be interpreted |
| `CONFLICTING_DUPLICATES` | Multiple records at a position contain conflicting genotypes |

### Important scientific limitations

These audit results must not be interpreted as direct measurements of total Neanderthal or Denisovan ancestry.

In particular:

1. A catalogue match is an observed allele match, not proof of inheritance from a particular archaic individual.
2. An unobserved position is not evidence that the individual lacks the variant.
3. Consumer DNA exports may have incomplete genomic coverage and variable genotype quality.
4. A single matching variant does not establish an archaic haplotype.
5. Establishing haplotype inheritance requires additional evidence, including phased genomic data and appropriate reference comparisons.
6. Catalogue counts cannot be compared as direct ancestry percentages.
7. The catalogues are not universal lists of all archaic-derived variants in human populations.

The project therefore reports observed matches, coverage and uncertainty separately.

## 5. Population ancestry and G25 analysis

Population comparisons may use Global25 coordinates and other published reference datasets.

The project distinguishes between:

- Genetic distance to a reference population.
- Statistical model fit.
- Estimated mixture proportions under a specified model.
- Historical population relationships.
- Direct genealogical descent.

These are different concepts.

A small genetic distance indicates similarity in the dimensions represented by the reference dataset. It does not establish direct descent from that population.

Likewise, a model's mixture coefficients depend on the selected reference populations and modelling assumptions. They should not automatically be interpreted as literal ancestral percentages.

### Simulated coordinates

Coordinates converted from admixture calculators such as HarappaWorld, Eurogenes K13/K15/K36 or other calculators must be clearly labelled as simulated or transformed coordinates.

They are not interchangeable with original Global25 coordinates. Comparisons across different coordinate sources require explicit validation.

## 6. Family comparisons

Comparisons between relatives may investigate:

- Shared SNP positions.
- Identical and differing unphased genotypes.
- Shared catalogue matches.
- Differences in observed genomic coverage.
- Possible inheritance patterns where suitable family data are available.

A shared unphased genotype does not establish which parent transmitted a particular allele.

Likewise, matching variants do not automatically establish a shared archaic haplotype or a particular historical ancestor.

Trio-based inheritance analysis should be distinguished from simple pairwise genotype comparison.

## 7. Data provenance and reproducibility

Every analysis should document:

- Original data source.
- Reference dataset and publication.
- Genome build.
- File format and coordinate conventions.
- Software and script version.
- Filtering and quality-control procedures.
- Number of records examined.
- Number of usable and missing positions.
- Limitations and assumptions.

Original source files should be preserved unchanged.

Derived files should be stored separately and named clearly. Where possible, analysis scripts should be retained alongside documentation so results can be independently reproduced.

## 8. Reporting standards

Research reports should be understandable to an informed general reader while preserving scientific accuracy.

Reports should:

- Distinguish measured results from interpretations.
- State when a result is exploratory.
- Include relevant sample sizes and coverage.
- Avoid unsupported ancestry percentages.
- Avoid implying direct descent from population similarity.
- Explain important methodological limitations.
- Cite original research and reference datasets.
- Avoid presenting uncertain historical hypotheses as established facts.

Unexpected or striking results should be independently checked before inclusion in a final narrative.

## 9. Privacy and data handling

Genetic information is highly personal and can reveal information about biological relatives as well as the individual tested.

This repository should remain **private** unless all affected participants have explicitly agreed to broader publication.

Before adding individual data:

- Obtain the participant's informed consent.
- Explain what data will be shared and who can access it.
- Avoid including unnecessary names, kit identifiers or identifying metadata.
- Do not publish raw genotype exports or individual-level variant files without explicit authorization.
- Review repository access periodically.

A participant's permission to participate in family research should not automatically be treated as permission to publish their raw genetic data.

## 10. Research philosophy

The central principle of this project is:

**Evidence first, interpretation second.**

Genetic data can reveal patterns of similarity, shared variation and possible population relationships. However, the historical explanations for those patterns require careful evaluation.

The project favours reproducible analysis, transparent uncertainty and scientifically defensible conclusions over dramatic or overly precise ancestry narratives.

---

*Extended Family DNA Analysis — Research repository*

*Maintained as a collaborative family research project. Individual reports and datasets should retain their own provenance, version history and methodological documentation.*
