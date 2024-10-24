You need to install the following dependencies prior to the workflow execution:

### [Polyfun](https://github.com/omerwe/polyfun)
``` 
git clone https://github.com/omerwe/polyfun
cd polyfun
conda env create -f polyfun.yml
conda activate polyfun
```

### [FINEMAP](http://www.christianbenner.com/)
```
wget http://www.christianbenner.com/finemap_v1.4.2_x86_64.tgz
tar -xvzf finemap_v1.4.2_x86_64.tgz
```

### [SuSiE](https://github.com/stephenslab/susieR) 
```
# install R package via conda
conda install conda-forge::r-susier
# or via R
install.packages("susieR")
```

### [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
```
# create and activate environment
conda create -c conda-forge -c bioconda -n snakemake snakemake
conda activate snakemake
```

### **Annotations** (**baseline LF2.2 model**) 
For estimating the functional priors can be downloaded from [here](https://broad-alkesgroup-ukbb-ld.s3.amazonaws.com/UKBB_LD/baselineLF_v2.2.UKB.polyfun.tar.gz). 
```
# download
wget https://broad-alkesgroup-ukbb-ld.s3.amazonaws.com/UKBB_LD/baselineLF_v2.2.UKB.polyfun.tar.gz
# unpack 
tar -xvzf baselineLF_v2.2.UKB.polyfun.tar.gz
```

### **Precomputed UKB LD matrices** (Alkes Price group) 
These LD matrices can be downloaded from an Amazon S3 bucket (**s3://broad-alkesgroup-ukbb-ld/UKBB_LD/**).
```
# if awscli is not available install via conda, mamba, or pip
conda install awscli
# download
aws s3 sync  s3://broad-alkesgroup-ukbb-ld/UKBB_LD/
```