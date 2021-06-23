### Database search

```bash
cd /scratch/user/jialiyu/projects/Irpex_proteome/analysis_June16-2021
# download ProluCID parameter file from http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml.
wget http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml
# modify the search.xml file for a correct path of your database fasta file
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

java -Xmx2560M -jar /scratch/user/jialiyu/software/prolucid13/ProLuCID1_3.jar \
$SCRATCH/projects/Irpex_proteome/data/12142020-cnf-1/ms2/ \ # the directory of ms2 files
./search.xml \ # the setting files with database path and setting parameters
20 # the number of threads
```
I got a problem on the threads. Although I requsted 20 tasks, it sometimes uses 20 threads, and sometimes uses 4 or 8 or even 1 thread. Need to check the stdout file to make sure it runs on the desired cores. It will takes more than 24 hours if runs on 1 core. Once I found not enough cores used by the job, I cancel it with `scancel out.jobID` and resubmit the job to make sure it uses the right number of threads.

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