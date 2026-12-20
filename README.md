# Spelunker
**SPE**cies-**L**evel profiling of **UN**resolved **K**-mer binned **E**nvironmental **R**eads

_spelunker_ is a nextflow-based pipeline optimized to classify pre-extracted family- and genus-level sequences to the species- and clade level. As input, _spelunker_ takes a folder containing unmapped and non-deduplicated (binned) BAM files, as provided by [quicksand](https://github.com/mpieva/quicksand) with the `1-extractedReads` folder for each mammalian family or genus.

For each input bam-file, _spelunker_ produces species- and clade-level composition profiles. See the profiles section for available mammalian families. _spelunker_ needs to run for each family separately.

![./assets/pipeline/workflow.png](./assets/pipeline/workflow.png)

## Output 

[To be done]

## Requirements

- singularity
- nextflow ≥v22.10

## Available Profiles

Currently available mammalian profiles:

- Hyaenidae
- Ursidae
- Canidae
- Felidae
- Elephantidae
- Rhinocerotidae
- Equidae
- Cervidae
- Bovidae

The species- and clade resolution is set for each profile in the assets/FAMILY/labels.tsv

## Usage

```
NXF_VER=24.04.4 nextflow run merszym/spelunker \
--split INPUT \
-profile PROFILE
```

INPUT is the directory with family- or genus-level binned sequences provided by [quicksand](https://github.com/mpieva/quicksand).

### Quickstart

[To be done]

### Customization

```
--trim           N       Trim N bases on each end of DNA reads before running kallisto (default: 3)
--maxlen         N       Remove reads longer than N from the BAM-files (default: 50)
--kallisto_mask  N       Mask any assignment lower than N 'est_counts' from the kallisto-plot (default: 25). Decrease for low coverage data
--outdir         STRING  Custom name for output directory
```

## DEV: Update kallisto and bowtie2 indices

### 1. consistency
Confirm that the contents of the labels and the genomes in the fasta-file match!

```
bash check_profile.sh assets/FAMILY/
```

### 2. create kallisto index

within the assets/FAMILY directory

```
singularity exec https://depot.galaxyproject.org/singularity/kallisto:0.44.0--h7d86c95_2 kallisto index -k 21 -i GROUP_k21.idx GENOMES.fa
```

### 3. update the bowtie index

```
cd bowtie_index/
bowtie2-build ../genomes.fasta GROUP
```
