# Process design and economics with BioSTEAM: study notebooks

Four notebooks that simulate chemical processes and work out what they cost, using [BioSTEAM](https://github.com/BioSTEAMDevelopmentGroup/biosteam), an open-source Python package for biorefinery design.

**These are study notebooks.** They follow the [BioSTEAM tutorials](https://biosteam.readthedocs.io/), and much of the code is theirs. I worked through them in August 2024.

<img src="images/distillation-flowsheet.png" width="100%" alt="Flowsheet of a distillation column with its condenser, reflux drum, pump and reboiler.">

*A distillation column separating ethanol from water, drawn by BioSTEAM from the simulation.*

## Notebooks

| Notebook | What it covers |
|---|---|
| [Getting started](biosteamtutorialone.ipynb) | Streams, utilities, a flash separator and a process with a recycle loop |
| [Distillation column](BiosSteam_DistillationColumn.ipynb) | Separating ethanol from water, with column design results |
| [Building process units](Process_development_tutorial.ipynb) | Writing a boiler from scratch, adding cost rules, and combining a tank, pump and heat exchanger |
| [Techno-economic analysis](TEA.ipynb) | Cash flow, production cost and rate of return for a sugarcane ethanol plant |

The repository name mentions life cycle assessment (LCA), but there are no LCA notebooks here yet.

## Inside the column

<img src="images/mccabe-thiele.png" width="60%" alt="McCabe-Thiele diagram for the ethanol and water column, showing 31 stages with the feed at stage 26.">

The stepped line counts the stages the column needs: 31, with the feed entering at stage 26.

## Running them

Each notebook has an "Open in Colab" button and installs BioSTEAM first. They were run with version 2.44.3, and later versions may behave differently. In the techno-economic notebook, restart the session after the install step if Python can't find `biosteam`.

## Credit and license

BioSTEAM and its tutorials are copyright (c) 2019-2023 BioSTEAM Development Group and shared under the University of Illinois/NCSA Open Source License, which is included in [LICENSE.txt](LICENSE.txt).
