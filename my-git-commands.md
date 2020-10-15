**1.git version**
git version 2.28.0.windows.1

**2. setup git in local by provide 2 info**

shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ git config --global user.name "Vidyasekaran"

shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ git config --global user.email "vidguru1008@gmail.com"

**3. Now list the config set**
shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ git config --global --list
user.email=vidguru1008@gmail.com
user.name=Vidyasekaran


**4. Clone a git repostory**

shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ git clone https://github.com/vidyasekaran/github-demo-udemy-jason.git
Cloning into 'github-demo-udemy-jason'...
warning: You appear to have cloned an empty repository.

shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ ls
github-demo-udemy-jason/

shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ cd github-demo-udemy-jason/

shant@DESKTOP-GC9DKFC MINGW64 ~/projects/github-demo-udemy-jason (master)
$ ls
shant@DESKTOP-GC9DKFC MINGW64 ~/projects/github-demo-udemy-jason (master)

**5. Status of a git repository**

shant@DESKTOP-GC9DKFC MINGW64 ~/projects/github-demo-udemy-jason (master)
$ git status

**6. Add a file to repository**

Our git files movement ---> Working Directory -> Staging Area -> Repository git folder -> Remote
$ echo "test git quick start deom" >> start.txt

$ git status
$ git add start.txt
$ git status
$ git commit -m "adding start text file"
$ git status
$ git push origin master - origin refers to github copy of our repository and master refers to our default and only branch in our repository.

Now our files will be pushed from working directory to remote by issuing  git push origin master command
Working Directory -> Staging Area -> Repository git folder -> Remote


To create a new git repository and push file to git 
---------------------------------------------------

1. login git and create a repository (vidyasekaran/currency-conversion-service
2. in local clone from parent directory example : C:\Users\shant\projects > git clone https://github.com/vidyasekaran/currency-conversion-service.git
3. above git clone would have created a directory :  C:\Users\shant\projects\currency-conversion-service
4. now copy all src and all contents  into C:\Users\shant\projects\currency-conversion-service
5. now do git add >  C:\Users\shant\projects\currency-conversion-service> git add .
6. do  git commit -m "test"
7. $ git push origin master
8. now check all files are availble from browser https://github.com/vidyasekaran/currency-conversion-service

Create a fresh project locally and 
----------------------------------
cd C:\Users\shant\projects

1. C:\Users\shant\projects> git init fresh-project  (creates fresh project)

2. cd /c/Users/shant/projects/fresh-project

3. ls -a
$ ls -a
./  ../  .git/

4. cd .git   you can see all folder and files that makes git repository
$ dir
config  description  HEAD  hooks  info  objects  refs

5. $ git status  
On branch master   (default branch git provides us)
No commits yet
nothing to commit (create/copy files and use "git add" to track)

6. create a file hipster.txt 

7. $git status   (shows untracked files to track it add it to local git first )
$ git status
On branch master

No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hipster.txt
nothing added to commit but untracked files present (use "git add" to track)

8. shant@DESKTOP-GC9DKFC MINGW64 ~/projects/fresh-project (master)
$ git add hipster.txt

9. now check git status

shant@DESKTOP-GC9DKFC MINGW64 ~/projects/fresh-project (master)
$ git status    (files are now in git staging area)
On branch master
No commits yet
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
   new file:   hipster.txt


For a project and then make changes 
-----------------------------------

for this project - https://github.com/vidyasekaran/starter-web.git
shant@DESKTOP-GC9DKFC MINGW64 ~/projects
$ git clone https://github.com/vidyasekaran/starter-web.git

cd starter-web
git add hipster
git status
git commit -m "hipster.txt added"
git pull origin master   (best practice to be in synch)
$ git push origin master


Listing Files tracked By git Meaning without git add file git-lsfiles won’t list anything.

git-lsfiles


Adding and committing a tracked file ( you can do this for a tracked file only)

git commit -am “test commit” 


If u have staged multiple files using git add and then do git commit -m “add files” than all tracked files will be committed to local git repo. Git add is used to stage modified file to git so that git status would show.

Recursively staging several files
—————————————————————————————————-

Go to parent directory and execute

> git add .
> git status
> git commit -m “add files”


Back out changes in git
—————————————————————————————————-
 
git add hipster.txt 

git status Shows upstaged file

If u want revert from staging to working directory stage Ie unstage

git reset HEAD level1-file.txt 

git status wud show this file is in staged.

If u want to revert back changes same file as in git 

git checkout —- level1-file.txt


Renaming file that is already committed always rename it before making any changes

git mv level3-file.txt level3.txt

Git status would show

Renamed: level3-file.txt -> level3.txt

git commit -m “renamed”






