# COBRA

**Combinatorial Optimization for Behavioral Response Analysis**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25192468.svg)](https://doi.org/10.5281/zenodo.25192468)
[![License: CC BY 4.0 (documents)](https://img.shields.io/badge/License-CC%20BY%204.0%20%28documents%29-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ERC](https://img.shields.io/badge/ERC-101264336-blue.svg)](https://cordis.europa.eu/project/id/101264336)

COBRA is an ERC Advanced Grant project at the [Transport and Mobility Laboratory (TRANSP-OR)](https://www.epfl.ch/labs/transp-or/) of [EPFL](https://www.epfl.ch), led by [Michel Bierlaire](https://orcid.org/0000-0002-5275-7692). It is funded by the European Union under grant agreement 101264336 and runs from 1 January 2027 to 31 December 2031 (60 months).

## About the project

Travel demand models are the workhorse of transport planning. They predict the choices individuals make — where to go, when, by which mode, along which route, and which mobility tools to own — and they underpin the design and evaluation of transport policy.

Two limitations have constrained these models for decades. First, the alternatives in a choice set must be explicitly enumerated, which becomes intractable when the set is combinatorial. Second, constraints are treated implicitly, although travel decisions are more often shaped by constraints than by preferences.

COBRA removes the need for explicit enumeration by representing constraints directly through **combinatorial optimization**. This methodological shift makes it possible to build a new generation of travel demand models that retain the full richness of advanced discrete choice frameworks — including latent variables capturing social norms, habitual behaviour, bounded rationality and equity concerns — while remaining scalable and realistic.

## Objectives

1. Validate and operationalize combinatorial choice models.
2. Enhance their scalability through advanced optimization and simulation methods.
3. Investigate their capacity to capture behavioural dynamics and social influences.
4. Assess their potential for applications beyond travel demand modelling.

## Repository contents

This repository is the project's umbrella archive. It collects the public outputs of COBRA and the material needed to produce them.

| Path | Contents |
| --- | --- |
| `publications/` | Papers and technical reports produced by the project. `publications/template/` holds the LaTeX template for COBRA technical reports. |
| `talks/` | Slide decks. `talks/template/` holds the Beamer template. |
| `code/` | Research software developed in the project, released under the MIT licence. |
| `COBRA_publication_and_presentation_guidelines.md` | The required workflow for papers, reports and slides, including the funding acknowledgement and logo rules. |
| `.zenodo.json` | Metadata used by the Zenodo–GitHub integration. |

Every release of this repository is archived automatically in Zenodo.

## Citing COBRA

Cite the **concept DOI** to refer to the project repository as a whole; it always resolves to the latest version:

> Bierlaire, M. (2026). *COBRA: Combinatorial Optimization for Behavioral Response Analysis*. Zenodo. <https://doi.org/10.5281/zenodo.25192468>

```bibtex
@misc{cobra,
  author    = {Bierlaire, Michel},
  title     = {{COBRA}: Combinatorial Optimization for Behavioral Response Analysis},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25192468},
  url       = {https://doi.org/10.5281/zenodo.25192468}
}
```

To cite a specific release, use its version DOI, listed on the [Zenodo record](https://zenodo.org/records/25192468). Individual papers, reports and datasets are cited through their own DOIs.

## Licence

| Path | Licence |
| --- | --- |
| `publications/`, `talks/`, `*.md` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `code/` | [MIT](code/LICENSE) |
| Metadata | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

## Funding

Funded by the European Union (ERC, COBRA, 101264336). Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Council. Neither the European Union nor the granting authority can be held responsible for them.

Official project record: [CORDIS 101264336](https://doi.org/10.3030/101264336).

<img src="https://erc.europa.eu/sites/default/files/2025-08/LOGO_ERC-FLAG_EU.png" alt="ERC and EU logo for Horizon Europe" width="220">

## Contact

Michel Bierlaire — [Transport and Mobility Laboratory](https://www.epfl.ch/labs/transp-or/), EPFL — [ORCID 0000-0002-5275-7692](https://orcid.org/0000-0002-5275-7692)
