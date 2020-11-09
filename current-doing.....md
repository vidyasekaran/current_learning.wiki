This completed so far to some extent

1.Sound Knowledge and Usage of AWS and its AWS API to use Amazon S3, SQS, SNS and DynamoDB.
2.Proficient in creating and managing AWS Infrastructure using cloudformation yaml templates.
3.Good Experience in using AWS CodePipeline to setup CICD Pipeline in ECS Fargate or ECS EC2 clusters. 
(I used In28minutes - udemy "Master AWS Fargate and ECS... course"
4.Good Experience in using docker, Kubernetes, Jenkins and git for microservices development. 
5. Create multiple projects and deploy in docker compose.
6. CICD using Jenkins 
7. Learn from udemy kalyan AWS EKS
8. join  github, java (brush up java versions and features) spring framework course and complete in udemy.

Git Complete: The definitive, step-by-step guide to Git
Your progress

local repository maintained : C:\Users\shant\projects
git repo : https://github.com/vidyasekaran/github-demo-udemy-jason

Good docker I learnt from
https://cognizant.udemy.com/course/docker-and-kubernetes-the-complete-guide/learn/lecture/11437124?start=0#content


AWS CloudFormation
till section 13: completed, need to start from 124  as 119 is creating code deploy in console

learn cloudformation designer from youtube..

resources in 
https://github.com/vidyasekaran/aws-cloudformation-simplified
D:\Udemy_Cloudformation_Kalyan\aws-cloudformation-simplified\03-StackConceps


To deploy docker image to ecs
https://dzone.com/articles/aws-ecs-with-codepipeline



docker commands to docker compse spring boot

git remote add origin https://github.com/vidyasekaran/spring-boot-dockercompose.git

D:\workspace\spring-boot-dockercompose> 

docker-compose up -d
docker logs -f order-service


Service mess - Istio 
-------------------

https://www.youtube.com/watch?v=nnxWMhy0mpA
https://kubernetes.io/docs/concepts/overview/components/

seperating out reliency patterns, authenticaion, authorization, distributed tracing out from each microservice and have it as a Side Car which runs inside same container and a control plane manages it. 

Envoy as data plane  (linkered) -- same as  kubernetes master 
Isito as Control plane  (nginix,conduit)  -- same as kubernetes slave node.



Skafold for Kubernetes

https://skaffold.dev/  -->Skaffold handles the workflow for building, pushing and deploying your application, allowing you to focus on what matters most: writing code

Use Helm a package manager for kubernetes for quicker development and deploy
https://github.com/vidyasekaran/kubernetes-crash-course/tree/master/12-helm

Skaflold for docker
https://skaffold.dev/docs/pipeline-stages/builders/docker/#:~:text=If%20you%20have%20Docker%20installed,which%20enables%20artifacts%20with%20BuildKit.

=======================

Spring Boot - Monitoring Spring Boot Microservices
--------------------------------------------------

Download and run promethius
D:\softwares\prometheus-2.22.1.windows-amd64\prometheus

check promethius @
http://127.0.0.1:9090/

Refer for configuration and monitoring
https://www.youtube.com/watch?v=2wr9njNdywk
https://github.com/Java-Techie-jt/spring-boot-micrometer

local project @ E:\build_complete_microservices\spring-boot-micrometer-master

for further E:\build_complete_microservices\spring-boot-micrometer-master