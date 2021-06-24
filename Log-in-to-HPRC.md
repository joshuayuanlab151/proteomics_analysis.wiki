### For Windows user:

Download [MobaXterm](https://mobaxterm.mobatek.net/) and follow the instructions to install on your computer. To login, in 'Session', click 'SSH'. In the host box, put 
- 'terra.tamu.edu' for Terra login 
- 'grace.tamu.edu' for Grace login

In username box, put your netID. And click 'OK'. You will be prompt to a terminal ask to put in your password. Then put your netID password in the terminal. **Notice!** You won't see the password or "*******" or "........", but it remembers what you type. Just type your password correctly and hit 'Enter'! 

The it will prompt for Duo Two Factor Authentication, type 1 and hit 'Enter', a Duo push in your App will ask you to confirm. Then you are in the HPRC! 

Please [refer this for MobaXterm usage](https://hprc.tamu.edu/wiki/HPRC:MobaXterm)!

Your screen will print something like this: 
```txt
Your current disk quotas are:
Disk       Disk Usage      Limit    File Usage      Limit
/home            131M        10G           137      10000
/scratch       55.48G         1T         62110     250000
Type 'showquota' to view these quotas again.
[username@terra2 ~]$ 
```
And it is ready to use!

### For Mac users:

Find the App 'Terminal' in your application and open it. If you don't know where it is, press 'command'+'space key', search for 'terminal', and the first pop up is the App!

If you frequently use terminal, I recommend [Iterm2](https://iterm2.com/) for Mac. Download it and install follow the instruction. It has color annotations for different file types. 

Now, in your terminal, type:
```bash
# For terra login
ssh username@terra.tamu.edu
# For grace login
ssh username@grace.tamu.edu
```
Replace `username` to you NetID and hit 'Enter'. It will ask you to put in your NetID password and type your password in. Please remember it won't see anything when you type the password but it remembers what you type. Once type in the correct password, hit 'Enter'. A Duo Two Factor Authentification will prompt out, type 1 and hit 'Enter', a Duo push in your App will ask you to confirm. Then you are in the HPRC! 

You will see this: 
```txt
Your current disk quotas are:
Disk       Disk Usage      Limit    File Usage      Limit
/home            131M        10G           137      10000
/scratch       55.48G         1T         62110     250000
Type 'showquota' to view these quotas again.
[username@terra2 ~]$ 
```
Now, you are successfully in the HPRC cluster!