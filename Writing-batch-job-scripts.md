Every time we login to HPRC, we are directed to a login node. Please don't run any computational intensive job on the login node, otherwise, you will be kicked out from the system. Things you can do on login node:
- create folders, files, and navigate the system and files.
- write scripts and codes.
- test for batch jobs. For example, before submitting a batch job, you can use a test dataset (should be very small!) to check if your scripts work for you.
- copy, delete or move files and folders.
- transfer files or folders
- small jobs, only need one or two nodes and can be finished within 10 minutes.

If we need to run jobs for more than an hour or need bigger RAM, we need to write a job script and submit it to the nodes for a job running. 
- [Nodes on Terra](https://hprc.tamu.edu/wiki/Terra:Intro)
- [Nodes on Grace](https://hprc.tamu.edu/wiki/Grace:Intro)

Please read the introduction of the system before submitting your batch job, and wisely choose which cluster you want to use for your job. Grace has a higher capacity and RAM than Terra!

Terra and Grace use the same batch system. Please read the instructions and examples on batch jobs:
- [Terra batch job syntex](https://hprc.tamu.edu/wiki/Terra:Batch_Processing_SLURM)
- [Grace batch job syntex](https://hprc.tamu.edu/wiki/Grace:Batch)

We can create a text file storing the scripts like `run_jobTitle.batch`. And submit the file to the system as:
```bash
sbatch run_jobTitle.batch
```

To check your job running status:
```bash
squeue -u netID
```
Replace `netID` with your own NetID.

If you notice some typo or errors in the scripts and need to stop the submitted batch job, you can cancel it. To cancel the job, you need to know your job ID. First check your running status, and find the job ID you want to cancel, then cancel it:
```bash
# Check your job status
squeue -u netID
# Cancel a running job
scancel jobID
```
