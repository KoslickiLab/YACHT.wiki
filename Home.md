# Welcome to YACHT!

## YACHT: a brief description
YACHT stands for **Y**es/No **A**nswers to **C**ommunity membership via **H**ypothesis **T**esting. It is a mathematically rigorous hypothesis test that determines the presence or absence of each genome from a reference database in a given metagenomic sample under user-defined threshold values. Specifically, the user is required to provide the following values in addition to a reference database and an unprocessed metagenomic sequencing sample: 1. a false negative rate $a$ which controls the sensitivity of the method. 2. A value $A$ that indicates the threshold of Average Nucleotide Identity (ANI) above which two organisms will be considered biologically identical. 3. the coverage $c$ needed for a given microbe's genome to be considered present in the sample. YACHT then outputs the a file indicating the presence and absence of each of the organisms among those in the reference database in the sample. For more detailed explanation of the method, refer to the associated [preprint](https://doi.org/10.1101/2023.04.18.537298).

### Citation
>Koslicki, D., White, S., Ma, C., & Novikov, A. (2023). YACHT: an ANI-based statistical test to detect microbial presence/absence in a metagenomic sample. bioRxiv, 2023-04.

`<iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FcfbJcfizQkEjG1k9sxkvrd%2FYacht%3Ftype%3Dwhiteboard%26node-id%3D0%253A1%26t%3Dg5ISyWsfCzOdAeTd-1" allowfullscreen></iframe>`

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

### Step 1. Reference genome database preparation

#### Option 1. Use pre-built databases
We require a reference database in the form of [Sourmash](https://sourmash.readthedocs.io/en/latest/) sketches of a collection of microbial genomes. You can either use one of the pre-created and ready-to-use databases that can be found [here]( https://sourmash.readthedocs.io/en/latest/databases.html) or create your own. Among the pre-created databases, we recommend the [GTDB genomic representatives database](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/gtdb-rs214/gtdb-rs214-reps.k31.zip), which can be be downloaded using the following code:

```bash
wget https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/gtdb-rs214/gtdb-rs214-reps.k31.zip
```
You can also use other databases, the only requirement is to have them downloaded in the "Zipfile collection" format.

#### Option 2. Sketch your own database
Alternatively, you can also use a custom database. All you need to do is to create a Sourmash sketch of the FASTA/FASTQ files of your reference database genome. Below is an example of how you can do it.

If you have a single FASTA file with one genome per record:

```bash
sourmash sketch dna -f -p k=31,scaled=1000,abund --singleton <your multi-FASTA file> -o training_database.sig.zip
```

If you have a directory of FASTA files, one per genome:

```bash
sourmash sketch dna -f -p k=31,scaled=1000,abund --singleton <your multi-FASTA file> -o training_database.sig.zip
```

For more information on Sourmash sketching, refer to [Sourmash documentation](https://sourmash.readthedocs.io/en/latest/) for details.

### Step 2. Sample preparation
The input metagenomic sample needs to be sketched as well. You should use the same k value (which stands for k-mer size) and scale factor as that of the reference database.

An example:
```bash
sourmash sketch dna -f -p k=31,scaled=1000,abund -o sample.sig.zip <input FASTA/Q file>
```

### Step 3. Preprocessing reference genome

### Step 4. Running YACHT

### Understanding the output

### Convert YACHT output to other popular output formats

