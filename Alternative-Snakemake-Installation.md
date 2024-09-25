## **Snakemake through micromamba**

The section below provides code to install Snakemake through micromamba which could work better for specific high computing clusters. Snakemake has to be installed to properly execute SAFFARI.

Micromamba is a tiny version of the mamba package manager. It is a statically linked C++ executable with a separate command line interface. It does not need a base environment and does not come with a default version of Python.
For more details see [here](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html).

Below you can find some generic instructions:

````
rm -r micromamba

mkdir -p micromamba/root

cd micromamba

wget -qO- https://urldefense.proofpoint.com/v2/url?u=https-3A__micro.mamba.pm_api_micromamba_linux-2D64_latest&d=DwIGaQ&c=shNJtf5dKgNcPZ6Yh64b-ALLUrcfR-4CCQkZVKC8w3o&r=o19kE4MYTvFgze2kPUqVdD7MOJgBmgv4RZNiJCZC4f0&m=T2TjZ658vD70FSfu4mlmkusvBvGwBGVhXOkewHN2BOIvRJHOf3NH-ySQacQV1y1A&s=cnNM6ATIcHA6S0YGDZE8LzYy8fiYF0oTpYHcOO_JKps&e=  | tar -xvj bin/micromamba

export MAMBA_ROOT_PREFIX=${PWD}/root

eval "$(./bin/micromamba shell hook -s posix)"

micromamba activate

micromamba create -c nodefaults -c conda-forge -c bioconda -c r -n snakemake snakemake conda conda-pack tqdm r-wavethresh "pyarrow>=3.0" "python=3.8" scikit-learn r-lattice r-ckmeans.1d.dp r-stringi bitarray r-base r r-matrixstats  networkx pyarrow fastparquet "rpy2<3.5.7|>=3.5.9" scipy r-devtools "numpy>=1.20" pandas r-expm pandas-plink pip "r-susier==0.11.92" packaging "r-base=4.1.3" "r-dplyr=1.0.9" "r-tidyr = 1.2.0" "r-readr=2.1.2" "r-ggplot2=3.3.5" "r-tibble=3.1.7" "r-purrr=0.3.4" "r-stringr=1.4.0" "r-forcats=0.5.1" "r-magrittr=2.0.1" "r-glue=1.6.2" "r-janitor=2.1.0" "r-cli=3.3.0" "r-readxl=1.4.2" "r-yaml=2.3.7"

micromamba activate snakemake

pip install bgen==1.2.10

conda-pack -p root/envs/snakemake -o snakemake.tar.gz

tacl p33 --upload snakemake.tar.gz

````

Thanks Dennis van der Meer (@denvdm) for the alternative code!



## **Minimal Snakemake installation**

Depending on the restrictions of different HPC clusters, I also provide below code for minimal snakemake installation:
````
`wget [https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh](https://urldefense.proofpoint.com/v2/url?u=https-3A__repo.anaconda.com_miniconda_Miniconda3-2Dlatest-2DLinux-2Dx86-5F64.sh&d=DwMFAg&c=shNJtf5dKgNcPZ6Yh64b-A&r=o19kE4MYTvFgze2kPUqVdD7MOJgBmgv4RZNiJCZC4f0&m=3-zSBZj0C-_sxjSFjfalvY7kRLSQF-x7tPQr1ueSAbw&s=XCQOLCheGx9l5VYSYEMWEfulTYSoDfaGFSihtyKZNcs&e=)`
`sh Miniconda3-latest-Linux-x86_64.sh`

`2. default environments`
`conda config --add envs_dirs ~/anaconda/envs/`
`conda config --add pkgs_dirs ~/anaconda/pkgs/`

`3. mamba`
`conda install -n base -c conda-forge mamba`

`4.snakemake full installation`
`conda activate base`
`mamba create -c conda-forge -c bioconda -n snakemake snakemake`
`conda activate snakemake`

`#environment configuration:`
`conda config --show envs_dirs`
`envs_dirs:  `
 `- /home/user/anaconda/envs`
  `- /home/user/miniconda3/envs`
  `- /home/user/.conda/envs`

`conda config --show pkgs_dirs`
`pkgs_dirs:`
  `- /home/user/anaconda/pegs`
````
