### Navigate clusters

Once login, you will be directed to your home directory. Ways to go home directory:
```bash
cd ~
cd /home/user/username
```
The first one is the abbreviation symbol representing home directory. The second one is the full path of your home directory, replace 'username' to your NetID.

### Change directory
The home directory has a small limited space and file numbers. Please don't put any data files or install software in your home directory. You should always go to `/scratch` for data storage or software install.

Everyone get a 1 T space on Terra in `/scratch`, should be the same on Grace.
```bash
cd /scratch/user/username # replace username to your netID.
cd $SCRATCH # a simple way to direct you to your own scratch location
```
### Create new folder
```bash
mkdir new_folder # new_folder can be any names you can remember what it is. avoid space in your folder name
```

### create new file
```bash
touch new_file.txt # can be any names or suffix you need. avoid space in your file name
```

### Move files
```bash
mv current_location new_location
```
current_location should be the path you have the files/directories now.      
new_location should be the path you want your files/directories move to.

This command move one file/directory at a time. If you want to move multiple files, one way is:
```bash
mv *txt new_folder
```
This will move all txt files in the current directory to new_folder.

### Copy files
```bash
# copy file
cp your_file a_new_file
# copy a folder
cp -r your_folder a_new_location
```
### delete files
```bash
# delete file
rm your_file
# detele a folder
rm -r your_folder
```
Be super careful with this command. The file after `rm` will be gone permanently. There is no trash folder or recycle folder in the system.

### Transfer files
Transfer files from local to HPRC:
```bash
# in your local terminal
scp /path/to/your/file username@terra.tamu.edu:/path/to/the/location/on/terra
```
Transfer files from HPRC to local:
```bash
# in your local terminal
scp username@terra.tamu.edu:/path/to/terra/file/ /your/local/location
```
Transfer files between clusters under your own account:
```bash
# from ada to terra, in ada system, do:
scp /path/to/your/file username@terra.tamu.edu:/path/to/your/terra/folder
# from ada to grace, in ada system, do:
scp /path/to/your/file username@grace.tamu.edu:/path/to/your/grace/folder
```
The above commands will ask you to enter your netID password and duo push every time you transfer a file. 

Transfer files between users:
```bash
# in your HPRC clusters, do:
scp /path/to/your/file another_username:/path/to/their/location/
```
The other user needs to enter their passwords and duo push to receive the file.

If transferring a folder, use:
```bash
scp -r /path/of/the/foler /destination/folder
```
The HPRC system recommend use `rsync` to transfer big files or the folds contain so many files. The advantage of `rsync` is that if the transferring break up due to bad internet connection or other issues, when you run it again, it will pick up at the place it left. `scp` will start from the beginning. 
```bash
# rsync one file
rsync sourse_file destination_folder
# rsync folder
rsync -av a_folder/ destination_folder # Note! with '/', only the contents in your folder will be transferred, without '/', your folder will be copied too!
```

### Use software installed on HPRC
```bash
module spider # search to see if the software is installed on the system, can follow with the software name.

module load <software> # load the software into your environment
# for example
module load Java # This will load Java into the environment you currently running.
```
### File navigation
Find a file:
```bash
find dir -name 'file_name' # dir is the folder you want to search for
```
Check file size:
```bash
ls -lh folder_name
```

Look through a file
```bash
head your_file_name # print the first 10 lines on your screen
tail your_file_name # print the last 10 lines on your screen
less your_file_name # this will open the file on the screen and you can roll up or down to read through it. Hit 'q' key to quit.
more your_file_name # this will print the file on the screen and press 'Enter' to load more. Hit 'q' key to quit.
wc -l your_file_name # count how many lines in your file
```
These commands only apply to human-readable files. It cannot read binary files.

One command is useful to know how many sequences are in your fasta file:
```bash
grep -c '>' /path/to/fasta/file
```