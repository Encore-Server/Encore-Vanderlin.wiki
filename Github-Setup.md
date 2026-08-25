# Installation
<hr>
## Step One : Git
Go (here)[https://git-scm.com/install/] and download what version you need.
Leave all settings to default when installing, if you're not sure what things do.

## Step Two : Register on Github
Make an account on Github! 

## Step Three : Configure Git
You're going to need to work in the Git console for this part.
Open up Git Bash and enter the following command with "YOUR NAME" replaced with your username.
> git config --global user.name "YOUR NAME"

Next, enter the following command with "YOUR EMAIL" replaced with.. your email.
> git config --global user.email "YOUR EMAIL"

(If you want a private email, read (this)[https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address])

## Step Four : TortoiseGit
Go (here)[https://tortoisegit.org/].
Install the latest stable release in either 32 bit or 64 bit depending on your system.
When installing, make sure to select **OpenSSH** instead of **TortoisePLink**

## Step Five : Forking Code
Log into Github and go to the repository you want to fork. 
Click the 'Fork' button near the top right. Proceed.

## Step Six : Cloning
Now we need to get the code on your system!
Find a place on your system to put the code.
Right click and select 'Git Clone'.
The URL should be the URL of your fork.

## Step Seven - Setting up TortoiseGit
Right click on the folder that you created through cloning.
Click on 'Remote' under 'Git'. 
There should be one thing in the list: 'Origin'. This is what your Github fork is called.
Next, in the 'Remote' box, type 'upstream'.
In the URL box, enter the upstream repository's URL ( in our case https://github.com/Encore-Server/Encore-Vanderlin )
Click Add New/Save.
Click Ok.

It should look like this: 
<img width="1282" height="1033" alt="image" src="https://github.com/user-attachments/assets/698872bb-431e-41d5-a697-341d94194d39" />






