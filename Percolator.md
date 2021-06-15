Percolator is a semi-supervised machine learning approach to identify target peptide-spectrum matches (PSM). Published in Nat Method (https://www.nature.com/articles/nmeth1113).

### Installation
First attempt: following the documentation from http://percolator.ms/. The installation steps is really hard to follow and needs root permission to get everything installed. 

Second attempt: find the percolator on Anaconda! Get it install via conda. https://anaconda.org/bioconda/percolator
```bash
module load Anaconda/3-5.0.0.1 # please stick to this anaconda version. terra only allow users to build their own environment and install conda packages on this version.

# Then create your own conda environment
conda create -n percolator

# Enter conda environment
source activate percolator
```
Once you enter the conda environment, you will see `(percolator)` before your username like this
```txt
(percolator)[username@terra1 ~]$
```
Install percolator in your own percolator environment.
```bash
conda install -c bioconda percolator
```
It will ask you if you want to install everything, type `y`, and hit enter. It takes a while to get all the dependencies and percolator installed.

Once it is finished, test if it can run successfully:
```bash
percolator -h
```
will print out the manual page! 

### Percolator after MSGFplus
After the percolator installed, every time when login to the server, and need to use percolator from conda, do
```bash
module load Anaconda/3-5.0.0.1 # load anaconda
source activate percolator # enter percolator conda environment
# And it is ready to use!
```

MSGFPlus output psm in `.mzid` format, which cannot be used directly to percolator. We need to convert the files with `msgf2pin` function from percolator. It takes target and decoy matches separately, so we need to search against the target and decoy database separately, following [this documentation](https://github.tamu.edu/YUAN-LAB/Proteomics_pipeline/wiki/Spectra-search-with-MSGFPlus). Now, we need to convert a batch of mzid to a pin file.
```bash
# msgf2pin takes one target.mzid and one decoy.mzid. If we have many search files and need to merge them, we can create a text file with all the target.mzid or all decoy.mzid.
find target/ -type f > target_f.txt
find decoy/ -type f > decory_f.txt
```
Convert mzid files.
```bash
msgf2pin target_f.txt decoy_f.txt --databases ../../database/11801db_cont.fasta ../../database/11801db_decoy.fasta -o pin.tsv
```
It will go through all the target psm and decoy psm, and write into a table `pin.tsv`.

Now we can run percolator using this `pin.tsv`.
```bash
../../software/crux-4.0.Linux.x86_64/bin/crux percolator --search-input concatenated --overwrite T --output-dir ./ pin.tsv
```
INFO: Elapsed time: 74.2 s
INFO: Finished crux percolator.

### [Spectral count](https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Spectral-count)