# Follow this tutorial

Below has examples : 
https://www.atlassian.com/git/tutorials/setting-up-a-repository 

https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud



# Find out which remote branch a local branch is tracking

https://stackoverflow.com/questions/171550/find-out-which-remote-branch-a-local-branch-is-tracking
E:\spring-cloud-streams-kafka-payment-router>git remote show origin

# To know which branch 

E:\spring-cloud-streams-kafka-payment-router>**git branch**


E:\spring-cloud-streams-kafka-payment-router>git branch -av


# Cut a new branch
https://www.atlassian.com/git/tutorials/learn-branching-with-bitbucket-cloud

E:\spring-cloud-streams-kafka-payment-router>git branch develop

# Swicth branch from master to develop

E:\spring-cloud-streams-kafka-payment-router>git checkout develop
Switched to branch 'develop'

E:\spring-cloud-streams-kafka-payment-router>git branch
* develop
  master


# Add some changes and push it to develop branch


E:\spring-cloud-streams-kafka-payment-router>**notepad pom.xml**

E:\spring-cloud-streams-kafka-payment-router>**git status**
On branch develop
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   pom.xml

no changes added to commit (use "git add" and/or "git commit -a")

E:\spring-cloud-streams-kafka-payment-router>**git add pom.xml**

E:\spring-cloud-streams-kafka-payment-router>**git commit -m "pom changes in develop"**
[develop d8c777d] pom changes in develop
 1 file changed, 1 insertion(+), 1 deletion(-)

E:\spring-cloud-streams-kafka-payment-router>**git push origin develop**
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 337 bytes | 337.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0
remote:
remote: Create pull request for develop:
remote:   https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router/pull-requests/new?source=develop&t=1
remote:
To https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router.git
 * [new branch]      develop -> develop

E:\spring-cloud-streams-kafka-payment-router>






# Make changes in develop directly in git and try to add some files in local and then push -  you will need to pull before u push

 git pull origin develop

you will get below error

E:\spring-cloud-streams-kafka-payment-router>git push origin develop
To https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router.git
 ! [rejected]        develop -> develop (fetch first)
error: failed to push some refs to 'https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

Now make changes - add - commit - pull - push


 git push origin master





https://stackoverflow.com/questions/24357108/git-updates-were-rejected-because-the-remote-contains-work-that-you-do-not-have

git: updates were rejected because the remote contains work that you do not have locally





# How to change the URI (URL) for a remote Git repository?
https://stackoverflow.com/questions/2432764/how-to-change-the-uri-url-for-a-remote-git-repository

git remote set-url origin new.git.url/here




# Create a repository in bitbucket and clone it then add files and commit it.

1. click on https://bitbucket.org/techguru1008/
2. click on Create repository
3. Provide a repository name which you will need to also create in local example: spring-cloud-streams-kafka-payment-router
4. git clone url
5. add new files
6. git add .
7. git push 


# Bit Bucket git commands cheat sheet
https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet?_ga=2.154640945.848674949.1610434031-1697570037.1610107924

C:\Users\shant\Downloads\SWTM-2088_Atlassian-Git-Cheatsheet
