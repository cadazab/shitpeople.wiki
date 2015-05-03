# Table of Contents
1. [Git basic comands](#git-basic-comands)
2. [Remote repository](#connect-your-local-with-your-remote-github-repository)

##Git basic commands
```
git --version
```
Shows the actual git version installed.   
***
```
git config --global user.name <your name>
git config --global user.email <your email>
```
Acount setings, if you will work with **GitHub**, your name/email should be the the same as you created it on your GitHub acount
***
```
git init
```
Starts a new repository
***
```
git status
```
Shows the actual branch and files that have been modified since the last commit
***
```
git add <file name>
```
Adds a file to the next commit
***
```
git add .
```
To add all files
***
```
git commit -m <your commit mesage>
```
Commit; save the last changes into the branch, and record the change with the commit message
***
```
git diff
```
You can view the difference between the file now and how it was at your last commit.
***
##Connect your local with your remote GitHub repository
```
git remote add <REMOTENAME> <URL>
```
Add remote connections
***
```
git remote set-url <REMOTENAME> <URL>
```
Set a URL to a remote
***
```
git pull <REMOTENAME> <BRANCH>
```
Pull in changes (Download)
***
```
git remote -v
```
View remote connections
***
```
git push <REMOTENAME> <BRANCH>
```
Push changes. (Upload)
>REMOTENAME refers to the name of the remote, by default is named **origin**. And the default principal branch is called **master**.

##Forks and Branches
Go to that site and click the fork button at the top right. Once the fork animation is complete, you've got a copy on your account. 
```
git clone <URLFROMGITHUB>
```
Clone in a local directory
***
```
git branch <BRANCHNAME>
```
create a branch
***
```
git checkout <BRANCHNAME>
```
Go into the branch
***



