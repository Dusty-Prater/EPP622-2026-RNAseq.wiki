## Lab Notebook Information

* Name: 
* Server: 
* GitHub Wiki URL: 
* Working Directory: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq`


<img width="128" height="109" alt="image" src="https://github.com/user-attachments/assets/70e99bae-1d9e-43d0-85b0-25301bc7f7af"  alt="Description of the figure" width="400" align="left">

Summary of Notebook. 


<br clear="all">




> *"The warnings come after the spells."*
Statement about issues encountered or any possible limitations (i.e. can this work on every data type. 
 

<br clear="all">




## Setup

### Directory Structure

We will be working in the directory called `rnaseq` from my home directory. To get our directory set up we did the following commands. 

```bash
mkdir rnaseq
cd rnaseq
mkdir analysis/  raw_data/
cd analysis
mkdir 01_fastqc/ 02_star/ 03_featureCounts/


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


## Step 2: Trimming

### Commands

Comments 

```
commands
```


## Step 3: Read Mapping

### Commands

Comments 

```
commands
```


## Step 4: Quantification

### Commands

Comments 

```
commands
```


## Step 5: Differential Expression

### Commands

Comments 

```
commands
```







### Results

* Path to MultiQC File: `/lustre/isaac24/proj/UTK0505/dprater6/rna_seq/analysis/01_fastqc/multiqc_report.html`



## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

