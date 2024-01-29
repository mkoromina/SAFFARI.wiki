## Welcome to the **SAFFARI** wiki!

## **S**tatistical **A**nd **F**unctional **F**ine-m**A**pping of GWAS **R**isk loc**I**: **SAFFARI** 

A comprehensive statistical and functional fine-mapping pipeline incorporating 4 methods (SuSiE, FINEMAP, Polyfun+SuSiE, Polyfun+FINEMAP), two reference panels (HRC, UKB) and two fine-mapping windows.
This workflow takes as an input GWAS summary statistics and outputs files for each method/reference panel/windows, in which the SNPs are ranked according to their posterior inclusion probability and the credible set.

There are two different branches that are currently supported:
- **main**: this branch can be used to run multiple GWAS at a time. (You can still run it for one GWAS at a time; to do this, you can also check the demo_oneGWAS/ folder.)
- **using_GWAS_QTL_dictionary**: this branch can be used to run multiple GWAS at a time using the GWAS_QTL_dictionary excel file by the Raj Group (stored by the Raj Group in the Minerva cluster).

The **pipeline** is comprised of the following **2 Snakemake modules:**
- fetching the correct UKB LD matrix name for each GWS locus (fetch_UKB_LD_names) while formatting accordingly the top loci file,
- running fine-mapping using GWAS summary statistics and LD reference panels (fine-mapping or fine-mapping_HRC)

## Dependencies
You need to install the following dependencies prior to the workflow execution.
- [Polyfun](https://github.com/omerwe/polyfun)
- [FINEMAP](http://www.christianbenner.com/)
- [SuSiE](https://github.com/stephenslab/susieR)
- [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
- Annotations (**baseline LF2.2 model**) for estimating the functional priors can be downloaded from [here](https://broad-alkesgroup-ukbb-ld.s3.amazonaws.com/UKBB_LD/baselineLF_v2.2.UKB.polyfun.tar.gz). 
- Precomputed UKB LD matrices (Alkes Price group) can be downloaded from an Amazon S3 bucket (**s3://broad-alkesgroup-ukbb-ld/UKBB_LD/**).

**Current Snakemake version used: 7.6.2.**

## General notes

- You will need to **activate the snakemake conda/mamba environment** prior to the pipeline execution. 
- Make sure to also follow the directory and file structures as found in the Github page ("workflow" and "resources", then "scripts" and "envs").
- Note that in order to run snakemake pipelines, you should follow one of the two options: 

a). set up a [slurm profile](https://github.com/Snakemake-Profiles/slurm) or a [lsf profile](https://github.com/Snakemake-Profiles/lsf), which will allow parallelization of job submission and execution. The pipeline's Snakemake modules can then be run simply by ```snakemake --profile slurm``` or ```snakemake --profile lsf``` respectively.

b). run ```snakemake -s Snakefile``` from the main directory, using screen sessions in your local cluster. In this case, make sure that you add the ```--use-conda``` flag in your command.
Job submission should look like this:
```snakemake -S Snakefile --use-conda --configfile config.yaml --cluster-config cluster.yaml```
Make sure to edit accordingly the cluster.yaml (name of the partition and the queue of your cluster/supercomputer).
- If you plan to run **multiple GWAS** at a time, then make sure you use the corresponding file with the **"_multiple"** extension and the `--configfile config.yaml` argument.
- You can use either the ```range.left``` and ```range.right``` ranges from the Ricopili LD clumping procedure or ```beginning``` and ```end``` 3Mb ranges which are part of output of the the first module (fetch_UKB_LD_names). These ranges can be arguments in the ```--start``` and ```--end``` flags of the fine-mapping rules within the Snakefiles.

## Inputs

To run this Snakemake pipeline with the different "modules", you will need two main inputs: 

(i) formatted and cleaned GWAS summary sumstats ( in a ```.gz``` format) and 

(ii) a list of top loci to finemap (stored as a ```.csv```file). 

GWAS sumstats should be cleaned and any duplicate SNPs shall be removed beforehand. Both the top loci file and the GWAS sumstats should include the columns as outputted from [Ricopili](https://sites.google.com/a/broadinstitute.org/ricopili/overview). Please check the files within the ```resources``` folder in this Github repository to get a better overview of the essential columns needed for both inputs.

Future improvements in the pipeline include creating Snakemake rules for GWAS sumstats pre-processing and outputting the top loci file. In the meantime, GWAS sumstats in a Ricopili-based format are accepted as an input.

GWAS columns from Ricopili-based sumstats include:
- ```CHR```    ```SNP```     ```BP```    ```A1```    ```A2```    ```FRQ_A_41917```    ```FRQ_U_371549```    ```INFO```    ```OR```    ```SE```    ```P```  ```ngt```    ```Direction```    ```HetISqt```    ```HetDf```    ```HetPVa```   ```Nca```    ```Nco```   ```Neff_half```
(Note: if you need to exclude additional SNPs according to the MAF, then FRQ ricopili columns shall be renamed).
(Note 2: minimum fields include a sample size parameter (n) and a whitespace-delimited input file with SNP rsids, chromosome and base pair info, and either a p-value, an effect size estimate and its standard error, a Z-score or a p-value.)

Top loci file is derived from the Ricopili clumping procedure and should include the minimum fields:
- ```SNP```    ```CHR```    ```BP```   ```range.left```    ```range.right```
(An example of a top loci file is provided within the resources folder; range.left and range.right are defined here as the 'fine-mapping windows').


## Credits

This work would not have been feasible without the contribution and wonderful work of other researchers:
- Omer Weissbrod,
- Jonathan Coleman,
- Ashvin Ravi,
- Brian Fulton-Howard,
- Brian Schilder.


## Issues

Shall any issues occur when running the pipeline, please feel free to open an issue on Github by providing a mini reproducible example. Contributions are also more than welcome!

