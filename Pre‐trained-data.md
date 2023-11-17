To improve the efficiency of the algorithm, we first preprocess the reference genome database by reducing its size based on certain parameters, namely, K-mer size and ANI threshold. The user choose their own reference genome database and customize these parameter values to suit their research needs. Here, we provide some pre-trained databases generated using some of the popular databases and commonly used parameters.

### Pre-training procedures
The exact algorithm for this process can be found in Algorithm 4 of the [preprint](https://www.biorxiv.org/content/10.1101/2023.04.18.537298v1.full). In short, given a collection of reference genomes, we first sketch them based on the K-mer size given. If two genome sketches have an ANI above the threshold given, the two genomes will be regarded as identical. The smaller of the two will then be removed and the larger one will be used as the representative of the two. 

### GTDB-RS214 databases
These databases were pre-trained using the 214 release of bacterial and archaeal data from GTDB, which GTDB spans 402,709 genomes organized into 85,205 species clusters. For more information on the raw data, refer to the statistics [here](https://gtdb.ecogenomic.org/stats/r214).


| K-mer size| ANI | Zip file   |
|----|----|----|
|21|0.8|[Download](https://zenodo.org/records/10113554/files/gtdb-rs214-reps.k21_0.80_pretrained.zip?download=1)|
|21|0.95|[Download](https://zenodo.org/records/10113530/files/gtdb-rs214-reps.k21_0.95_pretrained.zip?download=1)|
|21|0.995|[Download](https://zenodo.org/records/10113562/files/gtdb-rs214-reps.k21_0.995_pretrained.zip?download=1)|
|21|0.9995|[Download](https://zenodo.org/records/10113548/files/gtdb-rs214-reps.k21_0.9995_pretrained.zip?download=1)|
|31|0.8|[Download](https://zenodo.org/records/10113586/files/gtdb-rs214-reps.k31_0.80_pretrained.zip?download=1)|
|31|0.95|[Download](https://zenodo.org/records/10113538/files/gtdb-rs214-reps.k31_0.95_pretrained.zip?download=1)|
|31|0.995|[Download](https://zenodo.org/records/10113550/files/gtdb-rs214-reps.k31_0.995_pretrained.zip?download=1)|
|31|0.9995|[Download](https://zenodo.org/records/10113576/files/gtdb-rs214-reps.k31_0.9995_pretrained.zip?download=1)|
|51|0.8|[Download](https://zenodo.org/records/10113580/files/gtdb-rs214-reps.k51_0.80_pretrained.zip?download=1)|
|51|0.95|[Download](https://zenodo.org/records/10113540/files/gtdb-rs214-reps.k51_0.95_pretrained.zip?download=1)|
|51|0.995|[Download](https://zenodo.org/records/10113614/files/gtdb-rs214-reps.k51_0.995_pretrained.zip?download=1)|
|51|0.9995|[Download](https://zenodo.org/records/10113572/files/gtdb-rs214-reps.k51_0.9995_pretrained.zip?download=1)|

### Archaea

| K-mer size| ANI | Zip file   |
|----|----|----|
|   21      | 0.8 | [Download](https://zenodo.org/records/10113612/files/genbank-2022.03-archaea-k21_0.80_pretrained.zip?download=1)|
| 21        | 0.95| [Download](https://zenodo.org/records/10113598/files/genbank-2022.03-archaea-k21_0.95_pretrained.zip?download=1)|
| 21| 0.995| [Download](https://zenodo.org/records/10113604/files/genbank-2022.03-archaea-k21_0.995_pretrained.zip?download=1)|
| 21| 0.9995|[Download](https://zenodo.org/records/10113596/files/genbank-2022.03-archaea-k21_0.9995_pretrained.zip?download=1)|
|31| 0.8 | [Download](https://zenodo.org/records/10113534/files/genbank-2022.03-archaea-k31_0.80_pretrained.zip?download=1)|
|31|0.95|[Download](https://zenodo.org/records/10113608/files/genbank-2022.03-archaea-k31_0.95_pretrained.zip?download=1)|
|31|0.995|[Download](https://zenodo.org/records/10113556/files/genbank-2022.03-archaea-k31_0.995_pretrained.zip?download=1)|
|31|0.9995|[Download](https://zenodo.org/records/10113594/files/genbank-2022.03-archaea-k31_0.9995_pretrained.zip?download=1)|
|51|0.8|[Download](https://zenodo.org/records/10113602/files/genbank-2022.03-archaea-k51_0.80_pretrained.zip?download=1)|
|51|0.95|[Download](https://zenodo.org/records/10113566/files/genbank-2022.03-archaea-k51_0.95_pretrained.zip?download=1)|
|51|0.995|[Download](https://zenodo.org/records/10113570/files/genbank-2022.03-archaea-k51_0.995_pretrained.zip?download=1)|
|51|0.9995|[Download](https://zenodo.org/records/10113522/files/genbank-2022.03-archaea-k51_0.9995_pretrained.zip?download=1)|

### Fungi
| K-mer size| ANI | Zip file   | 
|----|----|----|
|21|0.8|[Download](https://zenodo.org/records/10113542/files/genbank-2022.03-fungi-k21_0.80_pretrained.zip?download=1)|
|21|0.95|[Download](https://zenodo.org/records/10113616/files/genbank-2022.03-fungi-k21_0.95_pretrained.zip?download=1)|
|21|0.995|[Download](https://zenodo.org/records/10113606/files/genbank-2022.03-fungi-k21_0.995_pretrained.zip?download=1)|
|21|0.9995|[Download](https://zenodo.org/records/10113552/files/genbank-2022.03-fungi-k21_0.9995_pretrained.zip?download=1)|
|31|0.8|[Download](https://zenodo.org/records/10113578/files/genbank-2022.03-fungi-k31_0.80_pretrained.zip?download=1)|
|31|0.95|[Download](https://zenodo.org/records/10113588/files/genbank-2022.03-fungi-k31_0.95_pretrained.zip?download=1)|
|31|0.995|[Download](https://zenodo.org/records/10113564/files/genbank-2022.03-fungi-k31_0.995_pretrained.zip?download=1)|
|31|0.9995|[Download](https://zenodo.org/records/10113584/files/genbank-2022.03-fungi-k31_0.9995_pretrained.zip?download=1)|
|51|0.8|[Download](https://zenodo.org/records/10113568/files/genbank-2022.03-fungi-k51_0.80_pretrained.zip?download=1)|
|51|0.95|[Download](https://zenodo.org/records/10113526/files/genbank-2022.03-fungi-k51_0.95_pretrained.zip?download=1)|
|51|0.995|[Download](https://zenodo.org/records/10113532/files/genbank-2022.03-fungi-k51_0.995_pretrained.zip?download=1)|
|51|0.9995|[Download](https://zenodo.org/records/10113536/files/genbank-2022.03-fungi-k51_0.9995_pretrained.zip?download=1)|

### Protozoa
| K-mer size| ANI | Zip file   | 
|----|----|----|
|21|0.8|[Download](https://zenodo.org/records/10113560/files/genbank-2022.03-protozoa-k21_0.80_pretrained.zip?download=1)|
|21|0.95|[Download](https://zenodo.org/records/10113574/files/genbank-2022.03-protozoa-k21_0.95_pretrained.zip?download=1)|
|21|0.995|[Download](https://zenodo.org/records/10113600/files/genbank-2022.03-protozoa-k21_0.995_pretrained.zip?download=1)|
|21|0.9995|[Download](https://zenodo.org/records/10113590/files/genbank-2022.03-protozoa-k21_0.9995_pretrained.zip?download=1)|
|31|0.8|[Download](https://zenodo.org/records/10113610/files/genbank-2022.03-protozoa-k31_0.80_pretrained.zip?download=1)|
|31|0.95|[Download](https://zenodo.org/records/10113544/files/genbank-2022.03-protozoa-k31_0.95_pretrained.zip?download=1)|
|31|0.995|[Download](https://zenodo.org/records/10113592/files/genbank-2022.03-protozoa-k31_0.995_pretrained.zip?download=1)|
|31|0.9995|[Download](https://zenodo.org/records/10113524/files/genbank-2022.03-protozoa-k31_0.9995_pretrained.zip?download=1)|
|51|0.8|[Download](https://zenodo.org/records/10113558/files/genbank-2022.03-protozoa-k51_0.80_pretrained.zip?download=1)|
|51|0.95|[Download](https://zenodo.org/records/10113546/files/genbank-2022.03-protozoa-k51_0.95_pretrained.zip?download=1)|
|51|0.995|[Download](https://zenodo.org/records/10113528/files/genbank-2022.03-protozoa-k51_0.995_pretrained.zip?download=1)|
|51|0.9995|[Download](https://zenodo.org/records/10113582/files/genbank-2022.03-protozoa-k51_0.9995_pretrained.zip?download=1)|
























































