# PHOENIX RapidFire: research and citation context

Tolhurst, Shields and Chong (2008), “Phoenix: Development and Application of a Bushfire Risk Management Tool,” is the foundational seed. Later technical guidance describes particular releases; it is not evidence that every feature existed in 2008.

## Reviewed starting points

- [PHOENIX research group overview](https://www.flarewildfire.com/software/phoenix-rapidfire/)
- [Technical reference: fire behaviour](https://firepredictions.atlassian.net/wiki/spaces/PH/pages/406192171/TRG+Chapter+5+Fire+Behaviour)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [Phoenix: Development and Application of a Bushfire Risk Management Tool](https://openalex.org/W2200246263) — Kevin G. Tolhurst; Brett Shields; Derek Chong (2008).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:24:48.346269+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2008 · W2200246263](https://openalex.org/W2200246263) | 1 | seed has no DOI; Crossref lookup not attempted | 270 / 270 |

Across these seeds: **1 distinct indexed references**,
**270 distinct indexed citing works**, and **271 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [Wind Speed Prediction Based on AM-BiLSTM Improved by PSO-VMD for Forest Fire Spread](https://doi.org/10.3390/fire9030110) — Haining Zhu; Shuwen Liu; Huimin Jia; Sanping Li; Liangkuan Zhu; Xingdong Li (2026).
- [Towards a fit-for-purpose fire simulator ecosystem](https://doi.org/10.1186/s42408-026-00566-5) — Hamish G. Clarke; Kate A. Parkins; Erica Marshall; Alexander I. Filkov; Timothy Neale; Gabrielle Miller; Thomas Duff; C. Symon; Trent D. Penman (2026).
- [Probability to Reality: Neural Network-Enhanced Bayesian Belief Network to Mapping Wildfires Vulnerability in Bromo, Indonesia](https://doi.org/10.1007/s12524-026-02485-z) — Bayu Satya Adhitama; Ika Siwi Supriyani; Karunika Diwyacitta; Yenni Vetrita; Andy Indradjad; Dony Kushardono; Fauzan Al Ayyubi; Olivia Maftukhaturrizqoh (2026).
- [Physics-Based Modelling of Pine Needle Surface Fires and a Single Douglas Fir Tree: Comparison with Experiments](https://doi.org/10.3390/fire9030112) — Mohamed Sharaf; Duncan Sutherland; Rahul Wadhwani; Khalid Moinuddin (2026).
- [New extensions of Cell2Fire software for fire risk analysis and evaluation in Chilean forests](https://doi.org/10.1016/j.envsoft.2026.107009) — Jaime Carrasco; José Ramón González‐Olabarria; Camilo Matus‐Olivares; Felipe Ulloa-Fierro; Felipe Soto; David Palacios; Rodrigo Mahaluf; Felipe de la Barra; Carolina Espinoza; Matias Vilches; Matilde Rivas; Fernando Badilla; Horacio Gilabert; Miguel Castillo; Jorge Saavedra; Fulgencio Lisón; Jordi García-Gonzalo; Andrés Weintraub (2026).
- [Models of Wildland Fire and Ember Spread](https://doi.org/10.48550/arxiv.2608.07761) — Kevin G. Speer; Bryan Quaife; Jie Sun (2026).
- [Incorporating fire severity mapping into fuel accumulation curves](https://doi.org/10.1016/j.scitotenv.2026.181574) — Christopher E. Gordon; Luke Collins; Meaghan E. Jenkins; Brett P. Murphy; Trung Duc Nguyen (Ted Nguyen); Owen Francis Price; Liubov Volkova; Christopher J. Weston; Rachael H. Nolan (2026).
- [Comparative Analysis of Wildfire Spread Models Under Differing Environmental Conditions in Central Europe](https://doi.org/10.3390/fire9070311) — Katrin Kuhnen; Mariana Silva Andrade; Mortimer M. Müller; Harald Vacik (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
