### Steps to install minikube  

### This is our Core page for minikube (It installs virtualbox etc, create kubernetes cluster, deploy pods etc all in one document)
https://minikube.sigs.k8s.io/docs/start/  

cd D:\Udemy_istio_HandsOnforKubernetes\Downloads+v3\warmup-exercise >

and follow along....



1. Bring your powershell in admin mode

2. To install minikube D:\softwares> choco install minikube

3. Start your cluster
minikube start

4. Interact with your cluster
kubectl get po -A

5. Deploy applications

Create a sample deployment and expose it on port 8080:

kubectl create deployment hello-minikube --image=k8s.gcr.io/echoserver:1.4
kubectl expose deployment hello-minikube --type=NodePort --port=8080

https://www.youtube.com/watch?v=5-LHcpkRA58
https://github.com/kubernetes/minikube

https://github.com/vidyasekaran/istio-fleetman

D:\> minikube dashboard   (brings up dashboard in UI)

6. Manage your cluster
minikube stop
minikube delete --all
minikube config set memory 16384 (increase memory limit)

**Browse the catalog of easily installed Kubernetes services:**

minikube addons list


### Starting Istio

D:\Udemy_istio_HandsOnforKubernetes\Downloads+v3\warmup-exercise> kubectl apply -f .\1-istio-init.yaml
D:\Udemy_istio_HandsOnforKubernetes\Downloads+v3\warmup-exercise> kubectl apply -f .\2-istio-minikube.yaml
D:\Udemy_istio_HandsOnforKubernetes\Downloads+v3\warmup-exercise> kubectl get po -n istio-system
