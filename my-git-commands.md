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

