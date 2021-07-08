### Installation
Download Prolucide from http://fields.scripps.edu/yates/wp/?page_id=821 and transfer the `prolucid13.tar.gz` file to your HPRC cluster.

To install the program, just simply decompress it as:
```bash
cd $SCRATCH/path/to/gz.file # enter the correct path of your prolucid gz file
tar -vzxf prolucid13.tar.gz
```
You will see these files get released in the folder:
```txt
data.tar  
jdom.jar  
lib  
libadd  
license.txt  
mzxmlviewer.jar  
processdb.jar  
prolucid1_3.tar  
scripts  
src
```
**Important Note!** None of these files are the executable prolucid search software, the search software is in the archive file `prolucid1_3.tar`. We need to extract files from it!
```bash
tar -xvf prolucid1_3.tar
```
Now, the executable program `ProLuCID1_3.jar` is in the folder and it is the one to run the database search. To test if it is working, simply do:
```bash
java -jar ProLuCID1_3.jar
```
You will see some descriptions printed on your screen like this:
```txt
java.lang.ArrayIndexOutOfBoundsException: 0
	at edu.scripps.pms.mspid.ProlucidSearchEngine.main(ProlucidSearchEngine.java:427)
Usage: java -Xmx500M ProlucidSearchEngine spectrumfilenameOrfolder searchparameterfile max_num_thread
Problematic run on tlogin-0301
```
It means it is ready to use!

### Database search
We use the target-decoy combined fasta file created from the [Database prep step](https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Database-preparation) for database search with ProLuCID.

Besides ms2 and fasta files, we need a parameterfile. I found it from the their publication: download ProluCID parameter file from http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml.

```bash
cd $SCRATCH/path/to/project/analysis_June16-2021 # go to your working directory
wget http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml
# modify the search.xml file for a correct path of your database fasta file in your text editor
```
Write a batch script `search_prolucid.batch` to submit on batch system.
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=TideSearch       #Set the job name to "JobExample1"
#SBATCH --time=24:00:00              #Set the wall clock limit to 24 hrs
#SBATCH --ntasks=20                   #Request 20 task
#SBATCH --mem=2G                  #Request 2G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

cd $SCRATCH/projects/Irpex_proteome/analysis_June16-2021 

module load Java # the running nodes don't have java automatcially, need to set it up first.

java -Xmx500M -jar $SCRATCH/software/prolucid13/ProLuCID1_3.jar \
$SCRATCH/projects/Irpex_proteome/data/12142020-cnf-1/ms2/ \
./search.xml \ 
20 
```
`$SCRATCH/projects/Irpex_proteome/data/12142020-cnf-1/ms2/` - the directory of ms2 files.       
`./search.xml` - the setting files with database path and setting parameters. Make sure the fasta file path is correct, and other parameters can be adjusted if needed.         
`20` - the number of threads.

I got a problem on the threads. Although I requsted 20 tasks, it sometimes uses 20 threads, and sometimes uses 4 or 8 or even 1 thread. Need to check the stdout file to make sure it runs on the desired cores. It will takes more than 24 hours if runs on 1 core. Once I found not enough cores used by the job, I cancel it with `scancel out.jobID` and resubmit the job to make sure it uses the right number of threads.

One user can submit at most 8 batch jobs at once as long as the SU is enough.
```bash
sbatch search_prolucid.batch
```
The `out.jobID` file will keep standard error and log information, check it to see if your job is running successfully as:
```bash
head out.jobID # replace 'jobID' to your job ID number. The number of threads used by the run will show up at the beginning of the file.
tail out.jobID # the last few lines will be updated every minute, one the job is done, it will show at the end of this file.
```

The output `.sqt` files are located in the same directory of input ms2 files. I would like to move them all to a new directory for the downstream analysis.

The bash scripts are put into a script file `$SCRATCH/projects/Irpex_proteome/analysis_June16-2021/move_sqt.sh`.
```bash
for dir in ../data/12*
do
BASE=$(basename $dir)
echo $BASE

mkdir search/$BASE
mv $dir/ms2/*sqt search/$BASE
done
```
Now, I have all `.sqt` files in `$SCRATCH/projects/Irpex_proteome/analysis_June16-2021/search`.

Let's move on to the [next step Percolator](https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Percolator-with-sqt).