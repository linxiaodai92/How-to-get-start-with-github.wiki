First log into your account in https://github.com

1.set up:
$git config --global user.name "Your Name Here"
$git config --global user.email "your_email@youremail.com"

2. create new repository
In your local machine:
$mkdir git
$git init
$git commit -m "first commit"
$git remote add origin https://github.com/linxiaodai92/How-to-get-start-with-github.git(new repository you created in github website)
$git push -u origin master


when you type push command, it will ask to to enter username and password for github
issue: if push doesn't work 
follow here: $git pull origin master 
             $git push origin master

 
create a new repository on the command line



…or push an existing repository from the command line

git remote add origin https://github.com/linxiaodai92/How-to-get-start-with-github.git
git push -u origin master

how to avoid to enter username and pwssd everytime:
follow pages here:
https://help.github.com/articles/checking-for-existing-ssh-keys/

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

3. rebase 
To squash four commits into one, do the following:

$ git rebase -i HEAD~4


4.Creating a remote called "github":

git remote add github git://github.com/jdoe/coolapp.git
git fetch github

5. List all remote branches:

git branch -r
  github/gh-pages
  github/master
  github/next
  github/pu

6.Create a new local branch (test) from a github's remote branch (pu):

git branch test github/pu
git checkout test


7. Merge changes from github's remote branch (pu) with local branch (test):

git fetch github
git checkout test
git merge github/pu


8.Update github's remote branch (pu) from a local branch (test):

git push github test:pu


9. Creating a new branch on a remote uses the same syntax as updating a remote branch. For example, create new remote branch (beta) on github from local branch (test):

git push github test:beta



10.Delete remote branch (pu) from github:
 
git push github 


Pushing to a remote
Use git push to push commits made on your local branch to a remote repository.

The git push command takes two arguments:

A remote name, for example, origin
A branch name, for example, master
For example:

git push  <REMOTENAME> <BRANCHNAME> 
As an example, you usually run git push origin master to push your local changes to your online repository.
