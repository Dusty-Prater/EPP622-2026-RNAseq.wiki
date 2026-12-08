## Lab Notebook Information

* Name: Dusty Prater
* Server: Isaac
* GitHub Wiki URL: https://github.com/Dusty-Prater/EPP622-2026-RNAseq/wiki
* Working Directory: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq`



<img width="128" height="109" alt="image" src="https://github.com/user-attachments/assets/0f4befd0-2609-40d8-87c4-e1e211044a87"  alt="Description of the figure" width="400" align="left">

This notebook holds all my code for analyzing the RNA-seq data for a frost experiment involving *Arabidopsis thaliana* (Photo Credit to Alan Cressler). We will be using a mix of softwares to process and analyze the data, inlcuding some interactive steps in R studio.  


<br clear="all">




> *"The warnings come after the spells."*

I really didn't have any issues running the following code. There was one code chunk in Step 4 that is interactive that did kick me out of R Studio, but I eventually got it to work.  

<br clear="all">




## Setup

### Directory Structure

We will be working in the directory called `rnaseq` from my home directory. To get our directory set up we did the following commands. 

```bash
mkdir rnaseq
cd rnaseq
mkdir analysis/  raw_data/
cd analysis
mkdir 01_fastqc/ 02_star/ 03_featureCounts/ 04_deseq2/ 05_GO_lab/

```

### Conda environment

We will be using the following conda environment `conda create -n rnaseq multiqc fastqc star subread`. It does take a while to install, so be aware of that. We activate it with `conda activate rnaseq`. 


<details>

<summary>Software Details</summary>


```bash
# Name                       Version          Build                 Channel
_openmp_mutex                4.5              20_gnu                conda-forge
_python_abi3_support         1.0              hd8ed1ab_3            conda-forge
alsa-lib                     1.2.16.1         h7cc23a3_1            conda-forge
annotated-types              0.8.0            pyhd8ed1ab_0          conda-forge
attrs                        26.1.0           pyhcf101f3_0          conda-forge
bzip2                        1.0.8            hda65f42_10           conda-forge
c-ares                       1.34.9           hebe6cf0_0            conda-forge
ca-certificates              2026.11.20       hbd8a1cb_0            conda-forge
cairo                        1.18.6           h9f5ca07_2            conda-forge
certifi                      2026.11.20       pyhd8ed1ab_0          conda-forge
charset-normalizer           3.5.2            h1114479_0            conda-forge
click                        8.5.1            pyh5ded981_0          conda-forge
coloredlogs                  15.0.1           pyhd8ed1ab_4          conda-forge
colormath                    3.0.0            pyhd8ed1ab_4          conda-forge
cpython                      3.15.2           py315hd8ed1ab_100     conda-forge
expat                        2.9.0            hd2095e1_0            conda-forge
fastqc                       0.13.0           hdfd78af_0            bioconda
font-ttf-dejavu-sans-mono    2.37             hab24e00_0            conda-forge
font-ttf-inconsolata         3.000            h77eed37_0            conda-forge
font-ttf-source-code-pro     2.038            h77eed37_0            conda-forge
font-ttf-ubuntu              0.83             h77eed37_4            conda-forge
fontconfig                   2.18.3           h4db4eae_2            conda-forge
fonts-conda-ecosystem        1                0                     conda-forge
fonts-conda-forge            1                hc364b38_1            conda-forge
giflib                       6.1.3            hebe6cf0_2            conda-forge
graphite2                    1.3.15           h54a6638_1            conda-forge
htslib                       1.24             ha79157c_0            bioconda
humanfriendly                10.0             pyh707e725_8          conda-forge
humanize                     4.17.0           pyh5ded981_0          conda-forge
icu                          79.1             py314hb486520_0       conda-forge
idna                         3.20             pyh5ded981_0          conda-forge
importlib-metadata           10.0.0           pyh5ded981_0          conda-forge
jinja2                       3.1.6            pyhcf101f3_1          conda-forge
jsonschema                   4.26.0           pyhcf101f3_1          conda-forge
jsonschema-specifications    2025.9.1         pyhcf101f3_0          conda-forge
kaleido-core                 0.2.1            h3644ca4_0            conda-forge
keyutils                     1.6.3            h7cc23a3_1            conda-forge
krb5                         1.22.2           hbc21106_2            conda-forge
lcms2                        2.20             h9073bf1_0            conda-forge
ld_impl_linux-64             2.46.1           default_hbd61a6d_103  conda-forge
lerc                         4.3.0            he78707d_0            conda-forge
libblas                      3.11.0           12_h4a7cf45_openblas  conda-forge
libcblas                     3.11.0           12_h0358290_openblas  conda-forge
libcups                      2.3.3            h7a8fb5f_6            conda-forge
libcurl                      8.23.0           ha042cf0_0            conda-forge
libdeflate                   1.26             h351257e_0            conda-forge
libedit                      3.1.20260512     pl5321h373387f_0      conda-forge
libev                        4.33             h280c20c_3            conda-forge
libexpat                     2.9.0            hd2095e1_0            conda-forge
libffi                       3.7.0            h81df57d_1            conda-forge
libfreetype                  2.14.3           ha770c72_2            conda-forge
libfreetype6                 2.14.3           h5e6c136_2            conda-forge
libgcc                       16.2.0           ha9f2e26_7            conda-forge
libgcc-ng                    16.2.0           h69a702a_7            conda-forge
libgfortran                  16.2.0           h69a702a_7            conda-forge
libgfortran5                 16.2.0           h6b99dfc_7            conda-forge
libglib                      2.90.1           hb382ddc_3            conda-forge
libgomp                      16.2.0           he0feb66_7            conda-forge
libharfbuzz                  15.1.0           h3ca84f1_0            conda-forge
libiconv                     1.18             h0cb94f2_3            conda-forge
libjpeg-turbo                3.2.1            h7cc23a3_0            conda-forge
liblapack                    3.11.0           12_h47877c9_openblas  conda-forge
liblzma                      5.8.3            hb03c661_1            conda-forge
liblzma-devel                5.8.3            hb03c661_1            conda-forge
libmpdec                     4.0.0            hb03c661_2            conda-forge
libnghttp2                   1.71.0           hc5e5977_0            conda-forge
libopenblas                  0.3.34           pthreads_hf13c14d_2   conda-forge
libpng                       1.6.59           h922cc85_0            conda-forge
libpsl                       0.23.1           h7fe8442_2            conda-forge
libsqlite                    3.54.1           hf739112_1            conda-forge
libssh2                      1.11.1           h6154650_1            conda-forge
libstdcxx                    16.2.0           h934c35e_7            conda-forge
libtiff                      4.7.2            h6d37cbf_2            conda-forge
libuuid                      2.42.4           hcfc3c73_1            conda-forge
libwebp-base                 1.6.0            hd42ef1d_1            conda-forge
libxcb                       1.17.0           hb83e432_3            conda-forge
libzlib                      1.3.2            h25fd6f3_3            conda-forge
markdown                     3.11.3           pyh5ded981_0          conda-forge
markdown-it-py               4.3.0            pyhd8ed1ab_0          conda-forge
markupsafe                   3.0.4            py315h4aa9e2b_5       conda-forge
mathjax                      2.7.7            ha770c72_3            conda-forge
mdurl                        0.1.2            pyhd8ed1ab_1          conda-forge
multiqc                      1.35             pyhdfd78af_2          bioconda
narwhals                     2.28.0           pyh5ded981_0          conda-forge
natsort                      8.4.0            pyhcf101f3_2          conda-forge
ncurses                      6.6              hdb14827_1            conda-forge
networkx                     3.7              pyhc364b38_0          conda-forge
nspr                         4.40             h76ac25a_0            conda-forge
nss                          3.118            h445c969_0            conda-forge
numpy                        2.5.5            py315h50affdf_1       conda-forge
openjdk                      25.0.2           h1602c4f_26           conda-forge
openjpeg                     2.5.4            heb1ab33_2            conda-forge
openssl                      3.6.5            h781a0a9_0            conda-forge
packaging                    26.3             pyhc364b38_0          conda-forge
pcre2                        10.49            h8b3dc9c_0            conda-forge
pillow                       13.0.0           py315hf58cf56_1       conda-forge
pip                          26.2.2           pyh145f28c_2          conda-forge
pixman                       0.46.4           h54a6638_3            conda-forge
plotly                       6.9.0            pyhd8ed1ab_0          conda-forge
polars                       2.1.0            pyh3138b34_0          conda-forge
polars-runtime-32            2.1.0            py311hb519a9e_0       conda-forge
polars-runtime-compat        2.1.0            py311haeeaf9e_0       conda-forge
pthread-stubs                0.4              h7cc23a3_1004         conda-forge
pyaml-env                    1.2.2            pyh5ded981_1          conda-forge
pydantic                     2.14.3           pyh5ded981_0          conda-forge
pydantic-core                2.50.4           py315h9eb62c9_1       conda-forge
pygments                     2.21.0           pyhcf101f3_0          conda-forge
python                       3.15.2           h6e52b48_100_cp315    conda-forge
python-dotenv                1.2.4            pyh5ded981_0          conda-forge
python-gil                   3.15.2           h4df99d1_100          conda-forge
python-kaleido               0.2.1            pyhd8ed1ab_0          conda-forge
python_abi                   3.15             9_cp315               conda-forge
pyyaml                       6.0.3            py315h178884a_3       conda-forge
readline                     8.3              hd6e31c0_1            conda-forge
referencing                  0.37.0           pyhcf101f3_0          conda-forge
regex                        2026.11.15       py315hb246bd9_0       conda-forge
requests                     2.34.2           pyhcf101f3_0          conda-forge
rich                         15.0.0           pyhcf101f3_0          conda-forge
rich-click                   1.9.9            pyhfa0c392_0          conda-forge
rpds-py                      2026.9.1         py315h80d437b_0       conda-forge
spectra                      0.0.11           pyhd8ed1ab_2          conda-forge
sqlite                       3.54.1           h3eb755c_1            conda-forge
star                         2.7.11b          h5814d7d_9            bioconda
subread                      2.1.1            h577a1d6_0            bioconda
tiktoken                     0.14.0           py315h1869751_1       conda-forge
tk                           8.6.13           noxft_h1df4ec4_4      conda-forge
tqdm                         4.70.1           pyhfa0c392_0          conda-forge
typeguard                    4.6.0            pyhcf101f3_0          conda-forge
typing-extensions            4.16.0           h69aa097_0            conda-forge
typing-inspection            0.4.5            pyh5ded981_0          conda-forge
typing_extensions            4.16.0           pyhcf101f3_0          conda-forge
tzdata                       2026e            h5d301ff_0            conda-forge
urllib3                      2.8.0            pyh5ded981_1          conda-forge
xorg-libice                  1.1.2            h280c20c_0            conda-forge
xorg-libsm                   1.2.6            h0d788c3_1            conda-forge
xorg-libx11                  1.8.14           hb83e432_0            conda-forge
xorg-libxau                  1.0.12           h7cc23a3_2            conda-forge
xorg-libxdmcp                1.1.5            h7cc23a3_2            conda-forge
xorg-libxext                 1.3.7            h7cc23a3_1            conda-forge
xorg-libxfixes               6.0.2            h7cc23a3_1            conda-forge
xorg-libxi                   1.8.4            h7cc23a3_0            conda-forge
xorg-libxrandr               1.5.5            h7cc23a3_1            conda-forge
xorg-libxrender              0.9.13           h7cc23a3_0            conda-forge
xorg-libxt                   1.3.1            h7cc23a3_1            conda-forge
xorg-libxtst                 1.2.6            h7cc23a3_0            conda-forge
xz                           5.8.3            ha02ee65_1            conda-forge
xz-gpl-tools                 5.8.3            ha02ee65_1            conda-forge
xz-tools                     5.8.3            hb03c661_1            conda-forge
yaml                         0.2.5            hebe6cf0_3            conda-forge
zipp                         4.1.2            pyh5ded981_0          conda-forge
zlib-ng                      2.3.3            hce19668_1            conda-forge
zstd                         1.5.7            hb78ec9c_7            conda-forge
```


</details>





## Step 1: Quality Assessment

### Commands

Okay so we want to get some initial quality control stats on our RNA-seq reads. Let's start by `cd 01_fastqc`. Here we will create our slurm script that will run *fast_qc* on our data: `nano run_fastqc.sh`


```{bash}
#!/bin/bash
#SBATCH --job-name fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=dprater6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# make output dir if it doesn't already exist
mkdir -p fastqc_output

# run fastqc on all files: since we didn't link our data to our folders, we need to give it the full path
fastqc --outdir ./fastqc_output -t 4 /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*.fastq.gz

# summarize with multiqc
multiqc ./fastqc_output
```


And with that script we can run `sbatch run_fastqc.sh`. It took my script about 15 minutes to run, but others say it took around 20 minutes. You can check your progress with `squeue --me`. Since we have relatively few samples, I also ran `tree` every few minutes to see the files start to populate. 


Once it is done, we should see the following with the `ls` command. 

```{bash}
fastqc_output  multiqc_data  multiqc_report.html  run_fastqc.sh  slurm-6613692.out
```


We are then going to `scp` the *multiqc_report* to our local machine. Since I always forget the syntax, here is the command I used. 

```bash
scp isaac:/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/01_fastqc/*html ./
```

I am also going to try to clean things up a bit and organize our slurm output files within each step. 

```bash
mkdir slurm_output_files/
mv slurm-6613692.out ./slurm_output_files/
```


### Results

* Path to MultiQC File: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/01_fastqc/multiqc_report.html`

So, if we look at this file on our local machine, there are just a few things we want to take note of. It is normal to have a relatively high percentage of duplicated reads (around 50-70%), as there will just be some genes that are always transcribed across all samples. Also check the **Mean Quality Scores** for each set of reads, as you would for short illumnia style reads. There are other diagnostics, but these two are most useful. 

In our case, we feel pretty good about both metrics, a reasonable level of duplication for RNA-seq and really high quality reads.


## Step 2: Mapping

### Commands

Okay so we are now going to map our reads to our reference genome. If this was data for SNP calling, we would want to trim our reads. We are doing differential gene expression analysis, so we don't care about the exact sequence of nucelotides, so long as they map to our genome. 


### Indexing 

With that in mind, we are going to go ahead and get started. First, we need to index our reads using *STAR*. We can `cd 02_star/` and make a slurm script `nano star_indexing.sh`. Here is the script I made: 

```{bash}
#!/bin/bash
#SBATCH --job-name star_index
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=dprater6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

mkdir -p Star_index

STAR \
--runMode genomeGenerate \
--genomeDir ./Star_index \
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/GCA_000001735.2_TAIR10.1_genomic.fna \
--runThreadN 8 \
--genomeSAindexNbases 12 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbGTFtagExonParentGene gene \
--sjdbGTFtagExonParentGeneName locus_tag \
--sjdbOverhang 149
```


#### Parameter Notey Notes

Here is a list of what the parameters in the `STAR` function do. 

* `--runMode`: *genomeGenerate* mode directs STAR to run genome indices generation job.
* `--genomeDir`: Path where we will store the indexes 
* `--genomeFastaFiles`: Path to our genome Multiple reference sequences (chromosomes) are allowed for each fasta file.
* `--runThreadN`: number of threads (depends on available cores , set at top to match)
* `--genomeSAindexNbases`: "length (bases) of the SA pre-indexing string. Typically between 10 and 15. Longer strings will use much more memory, but allow faster searches. For small genomes, the parameter –genomeSAindexNbases must be scaled down to min(14, log2(GenomeLength)/2 - 1)." - STAR manual
* `--sjdbGTFfile`: Path to annotation file `.gtf`. STAR can be run without annotations but is not recommended.In general, for --sjdbGTFfile files STAR only processes lines which have --sjdbGTFfeatureExon (=exon by default) in the 3rd field (column). The exons are assigned to the transcripts using parent-child relationship defined by the --sjdbGTFtagExonParentTranscript (=transcript id by default) GTF/GFF attribute.
* `--sjdbGTFtagExonParentTranscript`: For GFF3 formatted annotations you need to use "Parent".
* `--sjdbGTFtagExonParentGene`: GTF attribute name for parent gene ID (default ”gene id” works for GTF files)
* `--sjdbOverhang` specifies the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. This is typically `max(Read Length) -1` or 100-1 = 99, but our reads vary a bit so we will use 149.

#### Output

This took a few minutes to run, and using the `tree` command, you should have something like this in your directory. 

```{bash}
.
├── Star_index
│   ├── Genome
│   ├── Log.out
│   ├── SA
│   ├── SAindex
│   ├── chrLength.txt
│   ├── chrName.txt
│   ├── chrNameLength.txt
│   ├── chrStart.txt
│   ├── exonGeTrInfo.tab
│   ├── exonInfo.tab
│   ├── geneInfo.tab
│   ├── genomeParameters.txt
│   ├── sjdbInfo.txt
│   ├── sjdbList.fromGTF.out.tab
│   ├── sjdbList.out.tab
│   └── transcriptInfo.tab
├── slurm-6638871.out
└── star_indexing.sh
```

### Mapping

Okay now we can map our reads to our reference genome. The following code will map our reads and count them. So let's make our script `nano star_mapping.sh`.


```{bash}
#!/bin/bash
#SBATCH --job-name star
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=dprater6@utk.edu
#SBATCH --mem=64G

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for R1 in /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*1.fastq.gz
do
    # Get R2 name by switching the _1 with _2, retaining the full path
    R2="${R1/_1.fastq/_2.fastq}"

    # Build a short sample name.
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_1.fastq.gz}"

    echo "$R1 $R2 $SAMPLE"

    STAR \
     --genomeDir ./Star_index \
     --readFilesIn $R1 $R2 \
     --readFilesCommand zcat \
     --outFileNamePrefix ${SAMPLE}. \
     --outSAMtype BAM SortedByCoordinate \
     --runThreadN 8 \
     --outTmpDir ./tmp_${SAMPLE}

done
```


#### Parameter Notey Notes


* `--genomeDir`: Path for our indexing
* `--readFilesIn`: /path/to/FASTQ_file (RNA-seq data). - for gzipped files (*.gz) use `--readFilesCommand zcat`
* `--outFileNamePrefix`: prefix for all output files. You will need to add a period at the end to separate your sample name from STAR's output file extensions.
* `--outSAMtype`: output filetype (SAM default), we want sorted bam
* `--runThreadN`: number of threads / cores
* `--outTmpDir`: path to a directory that will be used as temporary by STAR - good to use when mapping multple samples so there isn't a collision in the tmp dir

#### Output

That took about 40 minutes for me to run. and we have a lot of output in our folder. 

```{bash}
Col_0h_rep1.Aligned.sortedByCoord.out.bam  Col_0h_rep3.Log.out                        Col_3h_rep2.SJ.out.tab
Col_0h_rep1.Log.final.out                  Col_0h_rep3.Log.progress.out               Col_3h_rep3.Aligned.sortedByCoord.out.bam
Col_0h_rep1.Log.out                        Col_0h_rep3.SJ.out.tab                     Col_3h_rep3.Log.final.out
Col_0h_rep1.Log.progress.out               Col_3h_rep1.Aligned.sortedByCoord.out.bam  Col_3h_rep3.Log.out
Col_0h_rep1.SJ.out.tab                     Col_3h_rep1.Log.final.out                  Col_3h_rep3.Log.progress.out
Col_0h_rep2.Aligned.sortedByCoord.out.bam  Col_3h_rep1.Log.out                        Col_3h_rep3.SJ.out.tab
Col_0h_rep2.Log.final.out                  Col_3h_rep1.Log.progress.out               Star_index
Col_0h_rep2.Log.out                        Col_3h_rep1.SJ.out.tab                     slurm-6638871.out
Col_0h_rep2.Log.progress.out               Col_3h_rep2.Aligned.sortedByCoord.out.bam  slurm-6639201.out
Col_0h_rep2.SJ.out.tab                     Col_3h_rep2.Log.final.out                  star_indexing.sh
Col_0h_rep3.Aligned.sortedByCoord.out.bam  Col_3h_rep2.Log.out                        star_mapping.sh
Col_0h_rep3.Log.final.out                  Col_3h_rep2.Log.progress.out
```

We are going to be interested in our stats files `*.Log.final.out` (stats per sample) and `*.ReadsPerGene.out.tab` (counting stats). 

* Path to stats files: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star`

#### Quality Control 

To make it a bit easier to look at our stats, we can use `multiqc .` and then copy our file to our machine `scp isaac:/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/multiqc_report.html ./`  


Looking briefly at the output, it looks like we had a high rate of mapping (~98%) and I don't see anything too concerning... 


### Results 

* Path to stats files: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star`
* Path to MultiQC File for Mapping Stats: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/multiqc_report.html`

## Step 3: Read Counting and Quantification

### Commands

Okay, so our mapping didn't give us the stats we wanted for with read counts. Instead, let's use `featureCounts`. Let's `cd 03_featurecounts/`. Once here, let's use this script, `nano run_feature_counts.sh`. It only took a few minutes to run, once I figured out why it was failing. 

```{bash}
#!/bin/bash
#SBATCH --job-name ftrCnts
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=dprater6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/*.bam
do

    # Build a short sample name. ../02_star/Col_0h_rep1Aligned.sortedByCoord.out.bam
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${BAM##*/}"
    SAMPLE="${SAMPLE%Aligned.sortedByCoord.out.bam}"

    echo "$BAM $SAMPLE"

    featureCounts \
    -p \
    -s 2 \
    -T 8 \
    -t gene \
    -g ID \
    -F GTF \
    -a /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
    -o ${SAMPLE}.counts.txt \
    $BAM
done
```

Once it runs, we should have some output like this, that I got from the `ls` command. 

```{bash}
Col_0h_rep1..counts.txt          Col_3h_rep1..counts.txt
Col_0h_rep1..counts.txt.summary  Col_3h_rep1..counts.txt.summary
Col_0h_rep2..counts.txt          Col_3h_rep2..counts.txt
Col_0h_rep2..counts.txt.summary  Col_3h_rep2..counts.txt.summary
Col_0h_rep3..counts.txt          run_feature_counts.sh
Col_0h_rep3..counts.txt.summary  slurm-6650966.out
```


#### Peaking at our files

I also decdied to peak at the files to see what they were like using the `head -n 20` command for one count file and its summary. 

```{bash}
# Program:featureCounts v2.1.1; Command:"featureCounts" "-p" "-s" "2" "-T" "8" "-t" "gene" "-g" "ID" "-F" "GTF" "-a" "/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff" "-o" "Col_0h_rep1..counts.txt" "/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/Col_0h_rep1.Aligned.sortedByCoord.out.bam" 
Geneid  Chr     Start   End     Strand  Length  /lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/Col_0h_rep1.Aligned.sortedByCoord.out.bam
gene-AT1G01010  CP002684.1      3631    5899    +       2269    674
gene-AT1G01020  CP002684.1      6788    9130    -       2343    692
gene-AT1G03987  CP002684.1      11101   11372   +       272     0
gene-AT1G01030  CP002684.1      11649   13714   -       2066    251
gene-AT1G01040  CP002684.1      23121   31227   +       8107    2028
gene-AT1G03993  CP002684.1      23312   24099   -       788     0
gene-AT1G01046  CP002684.1      28500   28706   +       207     0
```


```{bash}
Status  /lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/Col_0h_rep1.Aligned.sortedByCoord.out.bam
Assigned        50121985
Unassigned_Unmapped     0
Unassigned_Read_Type    0
Unassigned_Singleton    0
Unassigned_MappingQuality       0
Unassigned_Chimera      0
Unassigned_FragmentLength       0
Unassigned_Duplicate    0
Unassigned_MultiMapping 1423029
Unassigned_Secondary    0
Unassigned_NonSplit     0
Unassigned_NoFeatures   296437
Unassigned_Overlapping_Length   0
Unassigned_Ambiguity    143334
```

And then I ran `multiqc .` on these files from this directory and `scp isaac:/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/03_featureCounts/*.html ./` to look at the results on my local machine. 


## Step 4: Differential Expression

Okay, now that we have a raw count file of how many times a gene was expressed, we can jump into `R` and start analyzing the data. You could probably download the files onto your local computer and work with them (since they are relatively small), but I used **[ISAAC On-Demand](https://login2.isaac.utk.edu/pun/sys/dashboard)** with the following parameters: 

* Account: ISAAC-UTK0505
* Partition: short
* QOS: short
* Hours: 3
* Cores: 4
* Working directory: `/lustre/isaac24/proj/UTK0505/dprater6/rna-seq/analysis/04_deseq2`  
* Leave the rest alone

Once R loaded up, I made a markdown document (as I prefer it to the R script). I have included a copy of the Rmd file [here](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/RNA-seq_04_deseq2_DRP.Rmd) and the knitted html file [here](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/RNA-seq_04_deseq2_DRP.html). 

I will also include my code below with some additional commentary. I saved all the figures as PDF files (`scp isaac:/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/04_deseq2/*.pdf ./`) and will insert them below the appropriate code chunks. 

### R Commands

#### Library Setup 

The first thing we are going to do is to load in our libraries for this analysis. 

```{r, warning=FALSE, message=FALSE}
#Lets tell R where to find all the packages then load them all up
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))
library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)
library(pheatmap)
```

#### Check our working directory

```{r}
count_files <- list.files("../3_featureCounts", 
                           pattern = "\\.counts\\.txt$",
                           full.names = TRUE)
```


```{r}
getwd()
setwd("/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/04_deseq2")
```




#### Load counts, metadata, and create deseq objects

```{r}

count_files <- list.files("../03_featureCounts", pattern = "\\.counts\\.txt$",
                          full.names = TRUE)

# derive clean sample names from file names (strip path + suffix)

sample_names <- gsub("\\.counts\\.txt$", "", basename(count_files))
sample_names


```

```{r}
# featureCounts output format:
#   line 1  = "# Program:featureCounts ..." comment (skip with comment.char)
#   header  = Geneid, Chr, Start, End, Strand, Length, <bam path>  (one sample per file)
# We only need the Geneid (col 1) and the count column (last column, named
# after the bam file path used in the featureCounts command).
count_list <- lapply(count_files, function(f) {
  tab <- read.table(f, header = TRUE, sep = "\t", row.names = 1,
                    comment.char = "#", check.names = FALSE)
  tab[[ncol(tab)]]          # last column = counts for this sample's bam
})

count_matrix <- as.data.frame(count_list)
colnames(count_matrix) <- sample_names

# gene ids (same order/genes across all featureCounts files)
gene_ids <- rownames(read.table(count_files[1], header = TRUE, sep = "\t",
                                row.names = 1, comment.char = "#",
                                check.names = FALSE))
rownames(count_matrix) <- gene_ids

# make sure counts are integers for DESeq2
count_matrix[] <- lapply(count_matrix, as.integer)

head(count_matrix)

```

#### Build Meta Data File 

```{r}
#AI helped with this step. Orignal code was giving me a data frame full of NA's so it made a patterns and use "\\1" to get extract relevant information 

pattern <- "^Col_(0h|3h)_rep([0-9]+)[.]?$"


samples <- data.frame(
  sample_id = sample_names,
  time      = sub(pattern, "\\1", sample_names),
  replicate = as.integer(sub(pattern, "\\2", sample_names))
)

samples <- samples %>% 
  mutate(time = as.factor(time)) #Sanity check, R treats it as a character by default, and it didn't seem to change anything. But to be safe, I mutated it to factor


samples

```

#### Build the DESeq2 object

This is the set of steps that actual builds our model. We will also do a quick Quality Control step to make sure our data "look right".  


```{r}
dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData   = samples,
  design    = ~ time)


dds <- DESeq(dds)
# plot dispersion (I did some GUI interaction steps to save this as a PDF.)
plotDispEsts(dds)
```

<img width="384" height="327" alt="image" src="https://github.com/user-attachments/assets/ee45e20b-818b-4c0c-8ed4-f65f55095f72"  alt="Description of the figure" width="400" align="left">

So this is our Dispersion Plot, we have the pdf version [here](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/Dispersion_plot_pretty.pdf). We are running this as a diagnostic to make sure our data are behaving normally. The the **black dots** show counts of individual genes (the average of normalized counts) and their estimated dispersal (an aspect similar to but distinct from variance), and the **red trend line** shows the overall trend for all genes. The **black dots with blue circles** are flagged as outliers and ignored for the following analysis; the **blue dots** are the genes that are not considered outliers and kept for the analysis (they also go through the statistical process known as shrinkage). Since most of our points are falling along the fitted line, we feel pretty okay about our model. There are other diagnostics we could get from this plot, but they are a bit over my head. 


<br clear="all">





##### Summarize results


```{r}
# our simple model lets us make a very simple results object
res <- results(dds)

head(res)
```

And we get ... 


```{r}
## log2 fold change (MLE): time 3h vs 0h 
## Wald test p-value: time 3h vs 0h 
## DataFrame with 6 rows and 6 columns
##                  baseMean log2FoldChange     lfcSE      stat     pvalue
##                 <numeric>      <numeric> <numeric> <numeric>  <numeric>
## gene-AT1G01010  614.15923     -0.1428600 0.1049324 -1.361448 0.17337203
## gene-AT1G01020  642.99795     -0.0932285 0.1046000 -0.891286 0.37277573
## gene-AT1G03987    0.00000             NA        NA        NA         NA
## gene-AT1G01030  271.63232      0.4499450 0.1510182  2.979410 0.00288804
## gene-AT1G01040 2120.01043      0.0687299 0.0676306  1.016254 0.30950859
## gene-AT1G03993    1.81673      2.0912891 1.9489963  1.073008 0.28326742
##                     padj
##                <numeric>
## gene-AT1G01010 0.3160876
## gene-AT1G01020 0.5463496
## gene-AT1G03987        NA
## gene-AT1G01030 0.0107309
## gene-AT1G01040 0.4811333
## gene-AT1G03993 0.4519119
```

And lets run a summary ...

```{r}
summary(res)
```
```{text}
## 
## out of 26059 with nonzero total read count
## adjusted p-value < 0.1
## LFC > 0 (up)       : 4886, 19%
## LFC < 0 (down)     : 4501, 17%
## outliers [1]       : 12, 0.046%
## low counts [2]     : 2490, 9.6%
## (mean count < 2)
## [1] see 'cooksCutoff' argument of ?results
## [2] see 'independentFiltering' argument of ?results

```


```{r}
# order the results by smallest padj, then largest absolute log change
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]
```

##### Save for safety
```{r}
# save the file
write.csv(res_ord, file="star_featurecounts_results.csv")

```

#### Variance Stablizing Transformation

So all of our data we just worked with is worthless beyond this step. To get it to something usable (like information to make a PCA), we need to do some transformations. 


##### PCA 

Let's make a PCA. The pdf file is here. What we are trying to do with a PCA is to take high-dimensional data and compress it into smaller dimensions so we can start to look for patterns. Since our model is pretty simple, we should see two groups separated by time (our main factor). 


```{r}
# get a list of the groupings (to use in contrasts if > 2 groups are in your design)
resultsNames(dds)

# perform variance stabilization transformation (move data to a scale less influenced by highly expressed genes)
vsd <- vst(dds)

# plot a PCA using the vst object, color groups by time (0 vs. 3 hours)
plotPCA(vsd, intgroup = c("time"))

```
<img width="626" height="200" alt="image" src="https://github.com/user-attachments/assets/b2b4aa8e-840d-4e3a-85d2-547b09549004" />


##### Differential Expression Plots

```{r}
# create a contrast with alpha cutoff (first list item is condition from samples object)
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))

  ## Note: We are saying which genes are different in group 3hrs relative to group 0hrs here. 

# make a MA plot of differential expression
plotMA(res_time, ylim=c(-12,12))

```

<img width="629" height="373" alt="image" src="https://github.com/user-attachments/assets/c40e342f-51c9-471c-8d9c-47cebc5c965a" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/MA_plot_1_pretty.pdf)

```{r}
# now create a contrast in the opposite direction
res_time <- results(dds, alpha = 0.05, contrast = c("time", "0h", "3h"))

# does the MA plot look identical? It is mirrored about the y-axis
plotMA(res_time, ylim=c(-12,12))
```

<img width="548" height="335" alt="image" src="https://github.com/user-attachments/assets/d69a437d-78f9-462b-84b5-243096b4e635" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/MA_plot_2_pretty.pdf)

##### Volcano Plots

These are fun plots that show how all our expressed genes fall out statistically. The vertical axis shows the significance of each expressed gene (the higher the point, the smaller the p-value), and the x-axis shows the log fold expression change (a decreased expression on the left and an increased expression on the right). This often produces an image that looks like an erupting volcano, and we are often most interested in the genes that furthest from 0 on both axes. 

Here is how we can make a default one.  

```{r}
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])

# ...and sort based on log2fold values ()
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

# write the significant results to file
write.csv(res_sig, file="star_featurecounts_sig_results.csv")

#### make a ugly/busy volcano plot
EnhancedVolcano(res, x = 'log2FoldChange',
                title = 'Expressed Genes after 3 hrs',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)


```

<img width="710" height="416" alt="image" src="https://github.com/user-attachments/assets/0b294f26-85f4-44e7-990b-f4a7692d9fc3" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/Volcano_plot_ugly.pdf)

But there are lots of ways we can edit this figure. Here are some changes I made using the help of this [website](https://bioconductor.org/packages/3.23/bioc/vignettes/EnhancedVolcano/inst/doc/EnhancedVolcano.html#modify-cut-offs-for-log2fc-and-p-value-specify-title-adjust-point-and-label-size) 


```{r}
# make a slighlty prettier volcano plot
EnhancedVolcano(res, x = 'log2FoldChange',
                title = 'Expressed Genes after 3 hrs',
                lab = rep(NA, nrow(res)),
                pCutoff = 1e-200,
                FCcutoff = 2,
                col=c('#9498A0FF', '#9C6B4EFF', '#4269D0FF', 'red3'),
                y = 'padj',)

```

<img width="773" height="466" alt="image" src="https://github.com/user-attachments/assets/dc47d860-64ca-4d47-b195-49f29ee0b3db" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/Volcano_plot_pretty.pdf)


##### Single Gene Count Comparison

Here is how you can look at one particular gene to see what it is doing (maybe you had a hypothesis about one gene in particular). 

```{r}
# create a plot for a single gene using the normalized counts
plotCounts(dds, gene="gene-AT4G25480", intgroup="time")

```

<img width="786" height="459" alt="image" src="https://github.com/user-attachments/assets/e29737d1-e56c-446b-ba87-2f95d61db99f" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/gene-AT4G25480_normalized_count_plot.pdf)

##### Heat Maps

Heat maps are fun plots that show broad patterns across many data points. Here we are going to look at the top 20 most differentially expressed genes (ideally, we would want to see some genes associated with cold stress upregulated). 

**Top 20 Genes**

```{r}
# create a heatmap using the vst object from above (top 20 genes based on log2foldChange)
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 20)]

top_genes

```


```{r} 
mat <- assay(vsd)[top_genes, ]
mat <- mat - rowMeans(mat)
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```

<img width="659" height="392" alt="image" src="https://github.com/user-attachments/assets/d0417653-1e49-4fbe-95b0-e4ab123a1d60" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/Heat_map_plot_top_20_genes_pretty.pdf)


You can edit this, for looking at the top N genes by editing the following. 


**Top 50 Genes**

```{r}
top_genes <- rownames(res_sig)[head(order(res_sig$padj, -abs(res_sig$log2FoldChange)), 50)]
top_genes
```

```{r}
mat <- assay(vsd)[top_genes, ]
mat <- mat - rowMeans(mat)
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```

<img width="641" height="433" alt="image" src="https://github.com/user-attachments/assets/767a5d99-9901-4b4e-8916-0326c6c48160" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/Heat_map_plot_top_50_genes_pretty.pdf)

##### Cool interactive step

This is a cool function that plots your data and lets you interact with your data points. This is very hand if you have a handful of genes that are acting weird (super highly expressed or not following a pattern) so you can go in and do diagnostics. 

```{r, eval=FALSE}
plotMA(res_time, ylim=c(-12,12))

# run this, then click on a point on the plot, be sure to hit "Finish" in the upper right of the plot
idx <- identify(res$baseMean, res$log2FoldChange)

# now see the gene name of that point
rownames(res)[idx]

```


## Step 5: Gene Ontology (one step further)

Okay, so now that we have these stats, we want to see the bigger biological picture. We are going to do this through R Studio on Issac on Demand. So we will be using a **new directory** and the following parameters. 

Okay, now that we have a raw count file of how many times a gene was expressed, we can jump into `R` and start analyzing the data. You could probably download the files onto your local computer and work with them (since they are relatively small), but I used **[ISAAC On-Demand](https://login2.isaac.utk.edu/pun/sys/dashboard)** with the following parameters: 

* Account: ISAAC-UTK0505
* Partition: short
* QOS: short
* Hours: 3
* Cores: 4
* Working directory: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/05_GO_lab/`  
* Leave the rest alone

### R Commands

#### Library Set Up and Sanity Checks

```{r}
# Manually tell RStudio Server where to find the pre-installed R Packages
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))

# Load up the packages
library(clusterProfiler)
library(enrichplot)
library(tidyverse)
library(pathview)
library(DOSE)
library(gage)
library(pathview)
library("org.At.tair.db", character.only = TRUE)
```

```{r}
# confirm you've loaded up the Arabidopsis Database for GO
keytypes(org.At.tair.db)

```
#### Import and Wrangle DGE data

Just going to grab our data from the previous step and make a new copy of our results that have some more information attached. 


```{r}
# open the full results file from previous lab
df = read.csv("../04_deseq2/star_featurecounts_results.csv", header=TRUE)

# rename the former row variable (called X by default) to "gene"
names(df)[names(df) == "X"] <- "gene"

# make a new gene names column ("Name") by stripping off the "gene-" prefix using gsub function
df$Name <- sub("^gene-", "", df$gene)



anno <- AnnotationDbi::select(
  org.At.tair.db,
  keys      = unique(df$Name),
  keytype   = "TAIR",
  columns   = c("SYMBOL", "GENENAME")
) %>%
  group_by(TAIR) %>%
  summarise(
    gene_name        = paste(unique(na.omit(SYMBOL)), collapse = "; "),
    gene_description = paste(unique(na.omit(GENENAME)), collapse = "; "),
    .groups = "drop"
  )

df <- merge(df, anno, by.x = "Name", by.y = "TAIR", all.x = TRUE, sort = FALSE)
df <- df[order(df$padj), ]  # or match back to your original order if preferred

# replace empty strings (no annotation found) with NA
df$gene_name[df$gene_name == ""] <- NA
df$gene_description[df$gene_description == ""] <- NA

## we need the symbols too
symbols <- AnnotationDbi::select(
  org.At.tair.db,
  keys     = df$Name,
  keytype  = "TAIR",
  columns  = c("SYMBOL")
) %>%
  group_by(TAIR) %>%
  summarise(symbol = paste(unique(na.omit(SYMBOL)), collapse = "; "), .groups = "drop")

df <- merge(df, symbols, by.x = "Name", by.y = "TAIR", all.x = TRUE)



glimpse(df)

# write file with extra information
write.csv(df, "star_featurecounts_results_annotated.csv", row.names = FALSE)

```

#### process df into a list of genes with log fold changes


```{r}
# manually make a list of the log2fold change values only, starting number of genes
l2f_gene_list <- df$log2FoldChange
length(l2f_gene_list)

# make this a named list by adding the Name column (in same order as list we just made)
names(l2f_gene_list) <- df$Name

# remove any missing genes from our list, we didn't lose any genes
gene_list<-na.omit(l2f_gene_list)
length(l2f_gene_list)

# sort the list from greatest to least log2fold change values (this is critical!)
gene_list = sort(gene_list, decreasing = TRUE)

glimpse(gene_list)
```





#### GO Approach

We want to see if GO terms found in our genes tend to cluster near the top or bottom of our list (recall we just sorted it) ont = "ALL" means we want biological, molecular, and cellular terms, min and max GSS (gene set size) determine how small and large clusters of terms to the minGSS value here is rather low, but we have a stringent pvalueCutoff and use multiple testing correction (pAdjustMethod)

```{r}
gsea <- gseGO(geneList=gene_list,
              ont ="ALL",
              keyType = "TAIR",
              minGSSize = 10,
              maxGSSize = 1000,
              pvalueCutoff = 0.01,
              verbose = TRUE,
              OrgDb = org.At.tair.db,
              pAdjustMethod = "BH")

dotplot(gsea, showCategory=10, split=".sign") + facet_grid(.~.sign)

```
<img width="387" height="386" alt="image" src="https://github.com/user-attachments/assets/fa349a8f-a800-4eeb-9904-9a6a2405cf27" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/GO_method_dot_plot_pretty.pdf)

This is a the most informative plot for the big picture that I made. We can see that genes associated with "Response to Cold" and "Cold Aclimation" are activated, along with other general stress responses (e.g. decreased oxygen levels). This makes sense from a physiology perspective as cold temps induce very specific types of damage that the plant must either prevent (e.g. secrete a chemical cocktail to make a natural form of anti-freeze or deal with (e.g. form heat shock proteins to keep cellular machinery from slowing down), and it also causes general stress (e.g. decreased oxygen flow in cellular fluids due to thermodynamic principles, frost induced cavitation of xylem, etc.). I wrote more about this on my [blog](https://sites.google.com/view/dusty-prater/research-and-teaching/research/eco-phys/frost-tolerance?authuser=0) for a literature review for one of my  dissertation chapters. 

On the suppression side of things, it looks like we see some decreased expression of genes related to protein synthesis (maybe the cells are limiting energy consumption so only crucial frost tolerance products are produced) and for glucosinolates and glucosides (and some other broad categories tied into production of these, namely sulfur metabolism). Broadly, these are anti herbivore defense compounds. I think this could either be a similar case as above (energy rationing for frost tolerance products) or maybe some type of trade of (e.g. most insects die back when it gets cold, so maybe the plant naturally down regulates those genes when it gets cold.).  


Now we are going to do a ridgeline plot. These are my favorite type of figure to show differences between groups (*Death to Violin Plots!*). The most biologically interesting thing here is that we see a difference within the group of Cold Acclimation genes, with some being more enriched than others, perhaps this suggests that some of these genes only get triggered during certain phases of cold exposure (e.g. maybe some of these are more for sensing cold and others for dealing with a slight chill and others are for a last-ditch attempt to minimize frost induced embolism during super freezing weather).  


Suggestions for plot improvement. There are a lot of groups on here and it is a bit hard to read. Maybe there is a setting where we could thickening the 0 vertical line to make our results pop more, and maybe group the y axis groups by biological similarity.  

```{r}
# optional, but useful, plots
ridgeplot(gsea) + labs(x = "enrichment distribution")

```
<img width="365" height="365" alt="image" src="https://github.com/user-attachments/assets/65d0b1eb-fa38-4156-9075-351888dfbe5e" />

[Link to PDF](https://github.com/Dusty-Prater/EPP622-2026-RNAseq/blob/main/GO_method_ridge_line_plot_pretty.pdf)


# Results Summarized

* Path to MultiQC File for Raw Reads: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/01_fastqc/multiqc_report.html`
* Path to samtools Files for Mapping Stats: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/`
* Path to MultiQC File for Mapping Stats: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/02_star/multiqc_report.html`
* Path for DESeq2 Results Table: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/04_deseq2/star_featurecounts_sig_results.csv `




## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
.
└── analysis
    ├── 01_fastqc
    │   ├── fastqc_output
    │   │   ├── Col_0h_rep1_1_fastqc.html
    │   │   ├── Col_0h_rep1_1_fastqc.zip
    │   │   ├── Col_0h_rep1_2_fastqc.html
    │   │   ├── Col_0h_rep1_2_fastqc.zip
    │   │   ├── Col_0h_rep2_1_fastqc.html
    │   │   ├── Col_0h_rep2_1_fastqc.zip
    │   │   ├── Col_0h_rep2_2_fastqc.html
    │   │   ├── Col_0h_rep2_2_fastqc.zip
    │   │   ├── Col_0h_rep3_1_fastqc.html
    │   │   ├── Col_0h_rep3_1_fastqc.zip
    │   │   ├── Col_0h_rep3_2_fastqc.html
    │   │   ├── Col_0h_rep3_2_fastqc.zip
    │   │   ├── Col_3h_rep1_1_fastqc.html
    │   │   ├── Col_3h_rep1_1_fastqc.zip
    │   │   ├── Col_3h_rep1_2_fastqc.html
    │   │   ├── Col_3h_rep1_2_fastqc.zip
    │   │   ├── Col_3h_rep2_1_fastqc.html
    │   │   ├── Col_3h_rep2_1_fastqc.zip
    │   │   ├── Col_3h_rep2_2_fastqc.html
    │   │   ├── Col_3h_rep2_2_fastqc.zip
    │   │   ├── Col_3h_rep3_1_fastqc.html
    │   │   ├── Col_3h_rep3_1_fastqc.zip
    │   │   ├── Col_3h_rep3_2_fastqc.html
    │   │   └── Col_3h_rep3_2_fastqc.zip
    │   ├── multiqc_data
    │   │   ├── fastqc-status-check-heatmap.txt
    │   │   ├── fastqc_adapter_content_plot.txt
    │   │   ├── fastqc_per_base_n_content_plot.txt
    │   │   ├── fastqc_per_base_sequence_quality_plot.txt
    │   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
    │   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
    │   │   ├── fastqc_per_sequence_quality_scores_plot.txt
    │   │   ├── fastqc_sequence_counts_plot.txt
    │   │   ├── fastqc_sequence_duplication_levels_plot.txt
    │   │   ├── fastqc_sequence_length_distribution_plot.txt
    │   │   ├── llms-full.txt
    │   │   ├── multiqc.log
    │   │   ├── multiqc.parquet
    │   │   ├── multiqc_citations.txt
    │   │   ├── multiqc_data.json
    │   │   ├── multiqc_fastqc.txt
    │   │   ├── multiqc_general_stats.txt
    │   │   ├── multiqc_software_versions.txt
    │   │   └── multiqc_sources.txt
    │   ├── multiqc_report.html
    │   ├── run_fastqc.sh
    │   └── slurm_output_files
    │       └── slurm-6613692.out
    ├── 02_star
    │   ├── Col_0h_rep1.Aligned.sortedByCoord.out.bam
    │   ├── Col_0h_rep1.Log.final.out
    │   ├── Col_0h_rep1.Log.out
    │   ├── Col_0h_rep1.Log.progress.out
    │   ├── Col_0h_rep1.SJ.out.tab
    │   ├── Col_0h_rep2.Aligned.sortedByCoord.out.bam
    │   ├── Col_0h_rep2.Log.final.out
    │   ├── Col_0h_rep2.Log.out
    │   ├── Col_0h_rep2.Log.progress.out
    │   ├── Col_0h_rep2.SJ.out.tab
    │   ├── Col_0h_rep3.Aligned.sortedByCoord.out.bam
    │   ├── Col_0h_rep3.Log.final.out
    │   ├── Col_0h_rep3.Log.out
    │   ├── Col_0h_rep3.Log.progress.out
    │   ├── Col_0h_rep3.SJ.out.tab
    │   ├── Col_3h_rep1.Aligned.sortedByCoord.out.bam
    │   ├── Col_3h_rep1.Log.final.out
    │   ├── Col_3h_rep1.Log.out
    │   ├── Col_3h_rep1.Log.progress.out
    │   ├── Col_3h_rep1.SJ.out.tab
    │   ├── Col_3h_rep2.Aligned.sortedByCoord.out.bam
    │   ├── Col_3h_rep2.Log.final.out
    │   ├── Col_3h_rep2.Log.out
    │   ├── Col_3h_rep2.Log.progress.out
    │   ├── Col_3h_rep2.SJ.out.tab
    │   ├── Col_3h_rep3.Aligned.sortedByCoord.out.bam
    │   ├── Col_3h_rep3.Log.final.out
    │   ├── Col_3h_rep3.Log.out
    │   ├── Col_3h_rep3.Log.progress.out
    │   ├── Col_3h_rep3.SJ.out.tab
    │   ├── Star_index
    │   │   ├── Genome
    │   │   ├── Log.out
    │   │   ├── SA
    │   │   ├── SAindex
    │   │   ├── chrLength.txt
    │   │   ├── chrName.txt
    │   │   ├── chrNameLength.txt
    │   │   ├── chrStart.txt
    │   │   ├── exonGeTrInfo.tab
    │   │   ├── exonInfo.tab
    │   │   ├── geneInfo.tab
    │   │   ├── genomeParameters.txt
    │   │   ├── sjdbInfo.txt
    │   │   ├── sjdbList.fromGTF.out.tab
    │   │   ├── sjdbList.out.tab
    │   │   └── transcriptInfo.tab
    │   ├── multiqc_data
    │   │   ├── llms-full.txt
    │   │   ├── multiqc.log
    │   │   ├── multiqc.parquet
    │   │   ├── multiqc_citations.txt
    │   │   ├── multiqc_data.json
    │   │   ├── multiqc_general_stats.txt
    │   │   ├── multiqc_sources.txt
    │   │   ├── multiqc_star.txt
    │   │   ├── star_alignment_plot.txt
    │   │   └── star_summary_table.txt
    │   ├── multiqc_report.html
    │   ├── slurm-6638871.out
    │   ├── slurm-6639201.out
    │   ├── star_indexing.sh
    │   └── star_mapping.sh
    ├── 03_featureCounts
    │   ├── Col_0h_rep1..counts.txt
    │   ├── Col_0h_rep1..counts.txt.summary
    │   ├── Col_0h_rep2..counts.txt
    │   ├── Col_0h_rep2..counts.txt.summary
    │   ├── Col_0h_rep3..counts.txt
    │   ├── Col_0h_rep3..counts.txt.summary
    │   ├── Col_3h_rep1..counts.txt
    │   ├── Col_3h_rep1..counts.txt.summary
    │   ├── Col_3h_rep2..counts.txt
    │   ├── Col_3h_rep2..counts.txt.summary
    │   ├── Col_3h_rep3..counts.txt
    │   ├── Col_3h_rep3..counts.txt.summary
    │   ├── multiqc_data
    │   │   ├── featureCounts_assignment_plot.txt
    │   │   ├── llms-full.txt
    │   │   ├── multiqc.log
    │   │   ├── multiqc.parquet
    │   │   ├── multiqc_citations.txt
    │   │   ├── multiqc_data.json
    │   │   ├── multiqc_featurecounts.txt
    │   │   ├── multiqc_general_stats.txt
    │   │   └── multiqc_sources.txt
    │   ├── multiqc_report.html
    │   ├── run_feature_counts.sh
    │   ├── slurm-6650966.out
    │   ├── star_featurecounts_results.csv
    │   └── star_featurecounts_sig_results.csv
    ├── 04_deseq2
    │   ├── Dispersion_plot_pretty.pdf
    │   ├── Heat_map_plot_top_20_genes_pretty.pdf
    │   ├── Heat_map_plot_top_50_genes_pretty.pdf
    │   ├── MA_plot_1_pretty.pdf
    │   ├── MA_plot_2_pretty.pdf
    │   ├── PCA_plot_pretty.pdf
    │   ├── RNA-seq_DRP.Rmd
    │   ├── RNA-seq_DRP.html
    │   ├── Volcano_plot_pretty.pdf
    │   ├── Volcano_plot_ugly.pdf
    │   ├── gene-AT4G25480_normalized_count_plot.pdf
    │   ├── star_featurecounts_results.csv
    │   └── star_featurecounts_sig_results.csv
    └── 05_GO_lab
        ├── GO_method_dot_plot_pretty.pdf
        ├── GO_method_ridge_line_plot_pretty.pdf
        ├── RNA-seq_GO_lab_DRP.Rmd
        ├── RNA-seq_GO_lab_DRP_files
        │   └── figure-html
        │       ├── unnamed-chunk-4-1.png
        │       └── unnamed-chunk-5-1.png
        ├── ath04075.pathview.png
        ├── ath04075.png
        ├── ath04075.xml
        └── star_featurecounts_results_annotated.csv

```

