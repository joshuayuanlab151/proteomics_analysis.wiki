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
Two contaminant databases can be found:
