# Welcome to YACHT!

## YACHT: a brief description
YACHT stands for **Y**es/No **A**nswers to **C**ommunity membership via **H**ypothesis **T**esting. It is a mathematically rigorous hypothesis test that determines the presence or absence of each genome from a reference database in a given metagenomic sample under user-defined threshold values. Specifically, the user is required to provide the following values in addition to a reference database and an unprocessed metagenomic sequencing sample: 1. a false negative rate $a$ which controls the sensitivity of the method. 2. A value $A$ that indicates the threshold of Average Nucleotide Identity (ANI) above which two organisms will be considered biologically identical. 3. the coverage $c$ needed for a given microbe's genome to be considered present in the sample. YACHT then outputs the a file indicating the presence and absence of each of the organisms among those in the reference database in the sample. For more detailed explanation of the method, refer to the associated [preprint](https://doi.org/10.1101/2023.04.18.537298).

### YACHT workflow

![YACHT workflow](https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FcfbJcfizQkEjG1k9sxkvrd%2FYacht%3Ftype%3Dwhiteboard%26node-id%3D0%253A1%26t%3Dg5ISyWsfCzOdAeTd-1)

<img width="2543" alt="Yacht" src="https://github.com/KoslickiLab/YACHT/assets/44219340/406cdc8d-5eb5-4943-9fa2-34e8e0682050">


### Use case examples (temp)

[Contamination detection](https://github.com/KoslickiLab/YACHT/blob/use_case_examples/use_case_examples/contamination_detection_example/contamination_detection_example.md)

[Pathogen detection](https://github.com/KoslickiLab/YACHT/blob/use_case_examples/use_case_examples/pathogen_detection_example/pathogen_detection_example.md)


