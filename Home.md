# Welcome to YACHT!

YACHT is a mathematically rigorous hypothesis test for the presence or absence of organisms in a metagenomic sample, based on average nucleotide identity.

The associated preprint can be found at:  https://doi.org/10.1101/2023.04.18.537298. Please cite via:
>Koslicki, D., White, S., Ma, C., & Novikov, A. (2023). YACHT: an ANI-based statistical test to detect microbial presence/absence in a metagenomic sample. bioRxiv, 2023-04.

## YACHT: a brief description
YACHT stands for **Y**es/No **A**nswers to **C**ommunity membership via **H**ypothesis **T**esting. It is a statistical framework that determines the presence or absence of each genome from a reference database in a given metagenomic sample under user-defined threshold values.

## Installation
### Conda
A conda release will be coming soon. In the meantime, please install manually.

### Manual installation
YACHT requires Python 3 or higher. We recommend using a virtual environment (such as conda) to install YACHT. To create a virtual environment, run:
```bash
# Clone the repo
git clone https://github.com/KoslickiLab/YACHT.git
cd YACHT

# Create a conda environment for YACHT
conda env create -f env/yacht_env.yaml
conda activate yacht
```

## Usage
The workflow for YACHT is as follows: Create sketches of your reference database genomes and of your sample, create a reference dictionary matrix, and then run the YACHT algorithm.

