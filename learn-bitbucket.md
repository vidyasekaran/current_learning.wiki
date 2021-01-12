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

E:\spring-cloud-streams-kafka-payment-router>git branch

# Add some changes and push it to develop branch


E:\spring-cloud-streams-kafka-payment-router>**notepad pom.xml**

E:\spring-cloud-streams-kafka-payment-router>**git status**

E:\spring-cloud-streams-kafka-payment-router>**git add pom.xml**

E:\spring-cloud-streams-kafka-payment-router>**git commit -m "pom changes in develop"**


E:\spring-cloud-streams-kafka-payment-router>**git push origin develop**

E:\spring-cloud-streams-kafka-payment-router>


# Make changes in develop directly in git and try to add some files in local and then push -  you will need to pull before u push

 git pull origin develop

you will get below error

E:\spring-cloud-streams-kafka-payment-router>git push origin develop

To https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router.git

 ! [rejected]        develop -> develop (fetch first)

error: failed to push some refs to 'https://bitbucket.org/techguru1008/spring-cloud-streams-kafka-payment-router.git'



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


# git stash - How to Save Your Changes Temporarily

https://www.git-tower.com/learn/git/faq/save-changes-with-git-stash/



# Bit Bucket git commands cheat sheet

https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet?_ga=2.154640945.848674949.1610434031-1697570037.1610107924

C:\Users\shant\Downloads\SWTM-2088_Atlassian-Git-Cheatsheet
