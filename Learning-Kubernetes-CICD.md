Learning cicd with kalyan AWS EKS kubenetes masterclass 
--------------------------------------------------------

git : https://github.com/stacksimplify/kubernetes-fundamentals.git
local : D:\Udemy_aws_kubernetes_Kalyan\aws-eks-kubernetes-masterclass\03-Kubernetes-Fundamentals\kubernetes-fundamentals

Section 5 - creating frontend and backend services - for backend you create a deployment and clusterip service and for frontend 
you create deployment and node port service.

ngnix image is build where backend service is pointed refer for steps : https://github.com/stacksimplify/kubernetes-fundamentals/tree/master/05-Services-with-kubectl


------------

Sucessfully created ekscluster and setup RDS DB as external service, deployed usermgmt microservice to fetch detail from RDS return along with 2 other service and have setup ingress controller with context path routing to route request to all these services (which is application load balancer for EKS) and able to invoke and access the service.

Refer : Section 10 (EKS with ingress controller) and section Section 8 for RDS Creation.

Now need to focus on EKS devops Section 13.

---------------------------------------------------------------------------- 


1. Installed minikube in windows 10 using choclolately

2. Press Windows + X and select windows power shell (admin) and following 
https://kubernetes.io/docs/tutorials/hello-minikube/

3. Learnt kubernetes basics from - https://kubernetes.io/docs/tutorials/kubernetes-basics/

dockerrized springboot app - https://github.com/saiachyuth5/simple-spring


https://dzone.com/articles/build-and-deploy-a-spring-boot-app-on-minikube-par
https://mydeveloperplanet.com/2018/05/30/build-and-deploy-a-spring-boot-app-on-minikube-part-2/

blogs related to kubernetes deploy and code is found here
https://github.com/mydeveloperplanet/mykubernetesplanet


https://octopus.com/docs/guides/deploy-java-docker-app/to-k8s/using-octopus-cloud-jenkins-builtin
