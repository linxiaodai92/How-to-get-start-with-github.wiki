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