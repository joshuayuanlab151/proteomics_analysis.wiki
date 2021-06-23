To identify the peptides from ms/ms, we will need to search the spectrum against a protein database. It is important to have a good, non-redundant database for protein identification. 

For plant genomes, go to [Pythozome](https://phytozome-next.jgi.doe.gov/) to see if you can find an available genome that matches your species.

For fungal genomes, go to [MycoCosm](https://mycocosm.jgi.doe.gov/mycocosm/home) to find a genome that matches your species.

For bacteria genomes, need resources! 

### Clean your protein database
If you know or suspect your proteome has redundant protein sequences, run CD-HIT to remove it!
```bash
module load CD-HIT
cd-hit -c 1.0 -n 5 -i your_input_proteome.fasta -o output_proteome.fasta -d 0
```
`-c` sequence identity threshold, default is 0.9. Here we set it to 1, to remove the identical sequences.

The output fasta file should contain the proteins without redundancy. And you can check the number of proteins in your input and output fasta:
```bash
grep -c '>' your_input_proteome.fasta
grep -c '>' output_proteome.fasta
```
And you will know how many proteins get removed!

### Get contaminant sequence
Two contaminant databases can be found from this site: http://www.matrixscience.com/help/seq_db_setup_contaminants.html.     
One is from Max Planck with 250 sequences, and one is from global proteome machine with 116 sequences. They are both good to use.
```bash
# I used the one from Max Planck, download the file using the link from the website and transfer it to your cluster system
# add 'contaminant' label to the protein ID, easier to filter in the downstream analysis
sed 's/>/>contaminant_/g' contaminants.fasta > contaminants_fixed.fasta
```

### Create decoy database
To search the spectra, we use target-decoy strategy for an accurate identification of the peptide matches. The proteome from your species of interest is the target sequence, and we need to create decoy (usually is reversed sequence of the target sequence) database.   
**Important Note!** Some proteome has a star symbol '*' at the end of the sequence to indicate stop codon. The search software and protein identification software don't like it. We need to make sure there is no stars in the file, to check the file, do:
```bash
head your_protein.fasta
```
You can see if the protein sequences end with "*". If no, the file is good to go nest step, if yes, we need to remove the stars:
```bash
sed 's/*//g' your_protein.fasta > your_protein.nostop.fasta
```
We use this fasta file without stars to generate target-decoy database using 'DecoyDatabase' program from `OpenMS`.
```bash
# generate a target-decoy database using reversed sequence
module load OpenMS
DecoyDatabase -in your_protein.nostop.fasta contaminants_fixed.fasta -out output_protein_decoy.fasta -decoy_string decoy_
```
This will concatenate your species proteome and contaminant sequences together to make the decoy database. The output file has both target and reversed sequences. 

We will use this output fasta file as protein database to [run ProLuCID search](https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Spectra-search-with-ProLuCID)