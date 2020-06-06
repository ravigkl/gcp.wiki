# Overview of the Application
Here you will get a know how to provision an application hosted into GitHub named app
[GitHub App](https://github.com/kelseyhightower/app)

Deploy and manage Docker Container using kubectl

Break Application into microservices using K8s Deployments and Services

The application follows [12-Factor](https://12factor.net/) principle.

There are following images
* [Monolith App](https://github.com/kelseyhightower/monolith) - contains hello and auth
* [Auth Docker Image](https://hub.docker.com/r/kelseyhightower/auth)- auth service. generate JWT tokens for authenticated users
* [Hello Service Image](https://hub.docker.com/kelseyhightower/hello)- hello service
* [nginx](https://hub.docker.com/nginx) as frontend for auth and hello services

***
# Process for the setup
## Pre-requisites
* GCP subscription with enough credit

### From Cloud shell first setup the zone and the setup the K8S cluster
`$gcloud config set compute/zone us-central1-b`

The below command takes a few minutes to create VMs which will be used later on

`$gcloud container clusters create io`

## Get the sample code
`$git clone https://github.com/googlecodelabs/orchestrate-with-kubernetes.git`
`$cd orchestrate-with-kubernetes`
`$ls`

Now you have code. so let's try the k8s

## Kubernetes Setup
`$kubectl create deployment nginx --image=nginx:1.10.0`
Note: The deployments keep pods up and running even when the nodes they run on fail. In k8s, all containers run in a pod. Use the `kubectl get pods` command to view the running nginx container 

## Expose the container to outside access using kubectl expose
`$kubectl expose deployment nginx --port 80 --type LoadBalancer

After the above command execution, loadbalancer will be exposed on public ip and any services behind it would be accessed through loadbalancer

`$kubectl get services`  will provide the external ip. It takes sometime. So keep on re-running the command.

Once you have the external IP, you can test it by using curl
`$curl http://<External IP>:80`

## Kubernetes Components (Pods, Volumes, Services)

**At the core of Kubernetes is the Pod.**

Pods represent and hold a collection of one or more containers. Generally, if you have multiple containers with a hard dependency on each other, you package the containers inside a single pod.




