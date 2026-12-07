# Archived repository

**This repository is no longer maintained.**

Active development, updates, issue reporting and container builds
have moved to the BradburyPopGenLab repository:

https://github.com/BradburyPopGenLab/mapping_snakemake

This repository is retained for historical purposes only.



# run Snakemake to map reads and get a VCF 
A Snakemake workflow for mapping sequencing reads to a reference genome
and generating a Variant Call Format (VCF) file.

The workflow supports both Conda environments and Apptainer containers
and runs on high-performance computing (HPC) systems using SLURM.



## 1. Installation
Create and activate a dedicated Snakemake environment w dependencies:
```sh
mamba create --name snakemake python=3.11 snakemake -c conda-forge -c bioconda
conda activate snakemake # check snakemake version, should be > 8 
conda install -c conda-forge snakemake-executor-plugin-slurm apptainer
conda install bioconda::snakemake-executor-plugin-cluster-generic
```
If using Apptainer and it is not already available on your system:

```bash
mamba install -c conda-forge apptainer
```
Many HPC systems provide Apptainer through an environment module,
in which case a separate installation is not necessary.

## 2. Software deployment
The workflow supports two software deployment methods, with separate
rule implementations: `rules/conda/` and `rules/apptainer/`.
Set `deployment` in the config to choose the folder. It defaults to `conda` if
omitted:
The deployment method is specified in the configuration file and must
match the software deployment method supplied to Snakemake.

### Option A: Conda
Set the following in your configuration file:
```yaml
deployment: "conda"
```
... and run Snakemake with:
```bash
--software-deployment-method conda
```
Software environments will be created automatically as required by
the workflow.

### Option B: Apptainer
Set the following in your configuration file:
```yaml
deployment: "apptainer"
containers:
    pipeline: "docker://ghcr.io/bradburypopgenlab/mapping-snakemake:latest"
```
... and run Snakemake with:
```bash
--software-deployment-method apptainer
```

## 3. Workflow configuration
First download the workflow!

```bash
git clone https://github.com/BradburyPopGenLab/mapping_snakemake.git
cd mapping_snakemake
```

Before running the workflow, edit the configuration file to specify
the reference genome, sequencing data and analysis parameters.

### Reference genome
Configure the following fields:

```yaml
inputs:
    genome_fasta: "yourgenome_genomic.fna"
    assembly_id: "yourgenome_genomic"
    genome_download_url: "https://ftp.ncbi.nlm.nih.gov/path/to/yourgenome_genomic.fna.gz"
```

| Parameter | Description |
|---|---|
| `genome_fasta` | Filename of the uncompressed reference genome. |
| `assembly_id` | Identifier for the reference genome assembly. |
| `genome_download_url` | URL from which the reference genome can be downloaded. |
| `chromosomes_file` | Path to the chromosome list generated during genome indexing. Dont change this, unless you want to restict it to some specific chromosome(s), but keep the file name the same.|

### Downloading a reference genome - you do not need to do this, but if you already have it locally you can use it. 
If a download URL is provided, the `download_genome` rule downloads
and decompresses the reference genome into:

```text
<genome_output_dir>/<genome_fasta>
```

### Using an existing reference genome
If the reference genome is already available locally, place the
uncompressed FASTA file in the specified genome directory and leave
the download URL empty:

```yaml
genome_download_url: ""
```

For example:

```text
genome/yourgenome_genomic.fna
```

## 4. Preparing input files
### FASTQ files
The workflow expects paired-end sequencing reads with sample
identifiers matching those in the sample list.

For example:

```text
Sample01_R1.fastq.gz
Sample01_R2.fastq.gz
Sample02_R1.fastq.gz
Sample02_R2.fastq.gz
Sample03_R1.fastq.gz
Sample03_R2.fastq.gz
```

### Sample list
Create a text file containing one sample identifier per line,
without FASTQ suffixes.

For example, `sample.tab`:

```text
Sample01
Sample02
Sample03
```

The sample list can be generated automatically from the forward
FASTQ reads:

```bash
find . -type f -name "*_R1.fastq.gz" -printf "%f\n" |
    sed 's/_R1.fastq.gz$//' |
    sort -u > sample.tab
```

Replace `.` with the path to your sequencing data if necessary.

Check the contents and number of samples:

```bash
head sample.tab
wc -l sample.tab
```

Ensure that the sample-list path and sequencing-data paths in
your configuration file are correct.

## 5. Running the workflow
### Activate the Snakemake environment
```bash
conda activate snakemake
```

For long-running workflows on remote systems, consider running
Snakemake inside a persistent terminal session using `screen`
or `tmux`. 

```bash
screen -S mapping
```

### Configure Conda storage (optional)
If using Conda, you may wish to store environments and cached
packages outside your home directory, particularly on HPC
systems with limited home-directory storage.

```bash
export CONDA_ENVS_PATH="/path/to/conda/envs"
export CONDA_PKGS_DIRS="/path/to/conda/pkgs"

mkdir -p "$CONDA_ENVS_PATH" "$CONDA_PKGS_DIRS"
```

The location of environments created by Snakemake can also be
specified explicitly using:

```bash
--conda-prefix /path/to/snakemake/envs
```

### Configure Apptainer storage (optional)
If using Apptainer, the directory used to store container images
can be specified using:

```bash
mkdir -p "$PWD/containers" "$PWD/apptainer-cache"
export APPTAINER_CACHEDIR="$PWD/apptainer-cache"
# and then in the call 
--apptainer-prefix /path/to/containers # shown below 
```

I think its ok to set it to the working directory 

### Open-file limits
Variant calling across large numbers of samples may require many
files to be open simultaneously.

Check the current open-file limit:

```bash
ulimit -n
```

If necessary, increase the limit before running the workflow: 

```bash
ulimit -n 100000
```

### Dry run
Always perform a dry run before submitting the workflow.
This allows you to check input files, configuration settings
and the jobs that Snakemake intends to execute.

```bash
snakemake --configfile config_angsd.yaml \
    --software-deployment-method apptainer \
    --cores 1 \
    --dry-run
```

Replace `apptainer` with `conda` if using Conda deployment.

To generate a graphical representation of the workflow DAG
(requires Graphviz):

```bash
snakemake --configfile config.yaml --dag |
    dot -Tpdf > workflow_dag.pdf
```


## 6. HPC submission
### Creating a SLURM profile

Snakemake profiles are folders containing a `config.yaml` file. To create
your own profile, make a new folder under `profiles/`:

```bash
mkdir -p profiles/my_slurm
```

Create `profiles/my_slurm/config.yaml` with the SLURM settings for your
cluster, including its account and partition. Then select it with
`--profile profiles/my_slurm/` in your Snakemake command.

### CLOUD

Example submission using the cluster-generic executor and apptainer:

```bash
snakemake \
    --configfile config_angsd.yaml \
    --profile profiles/slurm/ \
    --software-deployment-method apptainer \
    --executor cluster-generic \
    --cluster-generic-submit-cmd \
        'sbatch --partition={resources.slurm_partition} --cpus-per-task={resources.cpus_per_task} --mem-per-cpu={resources.mem_per_cpu} --job-name={rule}' \
    --jobs 20 \
    --verbose \
    --rerun-triggers mtime \
    --rerun-incomplete
```

### General Purpose Science Cluster (GPSC)

Example submission using the SLURM executor and apptainer:
```bash
snakemake \
    --apptainer-prefix "$PWD/containers" \
    --configfile config_angsd.yaml \
    --software-deployment-method apptainer \
    --executor slurm \
    --profile profiles/slurm_gpsc/ \
    --rerun-incomplete

## if you need to increase memory for anything, ie. if your getting oom error for genome index rule, then just add --set-resources index_genome:mem_mb=32000 for example, this will be fix to be dynamic at some point

# or with conda 
snakemake \
    --configfile config_angsd_conda.yaml \
    --software-deployment-method conda \
    --executor slurm \
    --profile profiles/slurm_gpsc/ \
    --rerun-incomplete
```

To use Conda instead of Apptainer, update both the configuration
file and the `--software-deployment-method` argument.

## 7. Troubleshooting
### Missing input files
Check that:

- The sample identifiers match the FASTQ filenames.
- Both forward and reverse reads are available for each sample.
- Input paths in the configuration file are correct.
- The reference genome is available locally or can be downloaded.

### Storage or disk quota errors
Check the available storage and consider relocating Conda
environments, cached packages or Apptainer images to a project
or scratch directory.

### Too many open files
Check the open-file limit using:

```bash
ulimit -n
```

### Incomplete jobs
To resume the workflow following an interrupted or failed run,
repeat the original submission command with:

```bash
--rerun-incomplete
```

Snakemake will determine which outputs need to be generated
or regenerated.



### Things to do:
- make the mem requirement for indexing genome dynamic
