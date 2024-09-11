## Welcome to the **SAFFARI** wiki!

## **S**tatistical **A**nd **F**unctional **F**ine-m**A**pping of GWAS **R**isk loc**I**: **SAFFARI** 

A comprehensive statistical and functional fine-mapping pipeline incorporating 4 methods (SuSiE, FINEMAP, Polyfun+SuSiE, Polyfun+FINEMAP), two reference panels (HRC, UKB) and different ranges of fine-mapping windows.

This workflow takes as an input GWAS summary statistics and **outputs** files for each method/reference panel/windows, in which the SNPs are ranked according to their posterior inclusion probability and their inclusion in a 95% credible set.

There are two different branches that are currently supported:
- **main**: this branch can be used to run multiple GWAS at a time. (You can still run it for one GWAS at a time; to do this, you can also check the demo_oneGWAS/ folder.)
- **using_GWAS_QTL_dictionary**: customized for the Raj Group in Mount Sinai. This branch can be used to run multiple GWAS at a time using the GWAS_QTL_dictionary excel file provided by the Raj Group.

The **pipeline** is comprised of the following **2 Snakemake modules:**
- selecting the correct UKB LD matrix for each locus to be fine-mapped, while formatting accordingly the top loci file(fetch_UKB_LD_names),
- running the fine-mapping pipeline using GWAS summary statistics and LD reference panels (fine-mapping_multiple or fine-mapping_HRC_multiple)

## Dependencies
You need to install the following dependencies prior to the workflow execution:
- [Polyfun](https://github.com/omerwe/polyfun)
- [FINEMAP](http://www.christianbenner.com/)
- [SuSiE](https://github.com/stephenslab/susieR)
- [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
- Annotations (**baseline LF2.2 model**) for estimating the functional priors can be downloaded from [here](https://broad-alkesgroup-ukbb-ld.s3.amazonaws.com/UKBB_LD/baselineLF_v2.2.UKB.polyfun.tar.gz). 
- Precomputed UKB LD matrices (Alkes Price group) can be downloaded from an Amazon S3 bucket (**s3://broad-alkesgroup-ukbb-ld/UKBB_LD/**).

**Current Snakemake version used: 7.6.2.**

## General notes

- You will need to **activate the snakemake conda/mamba environment** prior to the pipeline execution. 
- Make sure to also follow the directory and file structures as found in the Github page ("workflow" and "resources", then "scripts" and "envs" as subdirectories within "workflow").
- To run the Snakemake pipeline, we strongly recommend setting up a **cluster profile**. Instructions for configurating profiles to run Snakemake jobs can be found [here](https://github.com/snakemake-profiles/doc). For example, you can set up a [slurm profile](https://github.com/Snakemake-Profiles/slurm) or a [lsf profile](https://github.com/Snakemake-Profiles/lsf), which will allow parallelization of job submission and execution. In that case, job submission would look like this: ```snakemake --profile slurm --configfile config.yaml```
- ```--configfile config.yaml```: make sure to list the correct top loci file per each Snakefile used. For ```fetch_UKB_names_LD_multiple```, we need the files with the extension of "_toploci.csv", and for ```finemapping_multiple```, we need the files with the extension of "_loci_ranges.tsv". 

!! Please note that the option [--cluster-config](https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html#cluster-configuration-deprecated) is deprecated.

- Options for fine-mapping windows: 
(i) ```range.right``` ranges, representing the GWS locus window, or, 
(ii) ```beginning``` and ```end```, representing a 3Mb window

Both are outputted as part of the ```fetch_UKB_LD_names``` Snakemake module. Both of these can also be standalone arguments in the ```--start``` and ```--end``` flags of the fine-mapping rules within the Snakefile.

## Inputs

1. To run this Snakemake pipeline with the different "modules", you will need two main inputs: (i) *formatted and cleaned GWAS summary sumstats* ( in a ```.gz``` format), and, (ii) *a list of top GWS loci for fine-mapping* (stored as a ```.csv```file). 

Both the top loci file and the GWAS sumstats should include the respective columns as outputted from [RICOPILI](https://sites.google.com/a/broadinstitute.org/ricopili/overview). Please check the files within the ```resources``` folder in this Github repository to get a better overview of the essential columns needed for both inputs. 

2. GWAS sumstats should be QC'ed and any duplicate SNPs shall be removed beforehand. 
GWAS columns from RICOPILI-based sumstats include:

```CHR```    ```SNP```     ```BP```    ```A1```    ```A2```    ```FRQ_A_41917```    ```FRQ_U_371549```    ```INFO```    ```OR```    ```SE```    ```P```  ```ngt```    ```Direction```    ```HetISqt```    ```HetDf```    ```HetPVa```   ```Nca```    ```Nco```   ```Neff_half```

If you need to exclude additional SNPs according to the MAF, then FRQ ricopili columns shall be renamed prior to pipeline executions.

Minimum fields include a sample size parameter (n) and a whitespace-delimited input file with SNP rsids, chromosome and base pair info, and either a p-value, an effect size estimate and its standard error, a Z-score or a p-value.)

3. The top loci file is derived from the RICOPILI clumping procedure and should include the minimum fields:

```SNP```    ```CHR```    ```BP```   ```range.left```    ```range.right```

An example of a top loci file is provided within the resources folder and ```range.left``` and ```range.right``` are defined here as the used fine-mapping windows. These columns can be customize and may include any other fine-mapping ranges as the user wants to. 


## Creditsm - Acknowledgements

This work would not have been feasible without the contribution and wonderful work of other researchers:
- Omer Weissbrod,
- Jonathan Coleman,
- Ashvin Ravi,
- Brian Fulton-Howard,
- Brian Schilder.


## Issues

Shall any issues occur when running the pipeline, please feel free to open an issue on Github by providing a mini reproducible example. Contributions are also more than welcome!

