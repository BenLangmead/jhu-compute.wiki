This page documents the specific issues with downloading dbGaP (protected) data from SRA.

This does NOT cover TCGA/CCLE/TARGET data from the GDC.  That is an entirely separate process.

For the general approach to downloading data from SRA, please see the [Download data from SRA](https://github.com/BenLangmead/jhu-compute/wiki/Download-from-SRA) page first:


While the download/convert mechanisms are the same for public and protected data (as documented in the page referenced above), the additional nuances of protected data can potentially add significant trouble to the process.

# Setting up your dbGaP project secure key
First, you need to have a decryption key loaded via `vdb-tools` in the compute environment where you're doing the downloading.  This is a *per-project* key.  So you'll have a different key for GTEx than for some other dbGaP project.

The key filename will look something like:
`dbGaP-8716.enc_key`

where the `8716` denotes the project ID and it'll have what is essentially a password string (mine has 16 characters) within it.

You will then use `vdb-config -i` to update your SRA-tools configuration (yes you'll need to install that ahead of time).

You may be able to directly edit the `~/.ncbi/user-settings.mkfg` file if you've already configured SRA-tools, despite the warning not to do this.

# Determining the correct project filesystem path to download to
Second, you need to be very careful about the filesystem path you download/convert the protected data to/in using `prefetch` and `fastq-dump`.  

The second requirement does not appear to be directly documented anywhere from the NCBI folks themselves but has been mentioned on filed issues.

