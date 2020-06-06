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


![Pods](https://github.com/ravigkl/gcp/blob/master/pods.jpeg)
In this example there is a pod that contains the monolith and nginx containers.

Pods also have Volumes. Volumes are data disks that live as long as the pods live, and can be used by the containers in that pod. Pods provide a shared namespace for their contents which means that the two containers inside of our example pod can communicate with each other, and they also share the attached volumes.

Pods also share a network namespace. This means that there is one IP Address per pod.

Now let's take a deeper dive into pods.

Creating Pods
Pods can be created using pod configuration files. Let's take a moment to explore the monolith pod configuration file. Run the following:

cat pods/monolith.yaml

The output shows the open configuration file:

apiVersion: v1
kind: Pod
metadata:
  name: monolith
  labels:
    app: monolith
spec:
  containers:
    - name: monolith
      image: kelseyhightower/monolith:1.0.0
      args:
        - "-http=0.0.0.0:80"
        - "-health=0.0.0.0:81"
        - "-secret=secret"
      ports:
        - name: http
          containerPort: 80
        - name: health
          containerPort: 81
      resources:
        limits:
          cpu: 0.2
          memory: "10Mi"
There's a few things to notice here. You'll see that:

your pod is made up of one container (the monolith).
you're passing a few arguments to our container when it starts up.
you're opening up port 80 for http traffic.
Create the monolith pod using kubectl:

kubectl create -f pods/monolith.yaml

Examine your pods. Use the kubectl get pods command to list all pods running in the default namespace:

kubectl get pods

Note: It may take a few seconds before the monolith pod is up and running. The monolith container image needs to be pulled from the Docker Hub before we can run it.

Once the pod is running, use kubectl describe command to get more information about the monolith pod:

kubectl describe pods monolith

You'll see a lot of the information about the monolith pod including the Pod IP address and the event log. This information will come in handy when troubleshooting.

Kubernetes makes it easy to create pods by describing them in configuration files and easy to view information about them when they are running. At this point you have the ability to create all the pods your deployment requires!

Interacting with Pods
By default, pods are allocated a private IP address and cannot be reached outside of the cluster. Use the kubectl port-forward command to map a local port to a port inside the monolith pod.

From this point on the lab will ask you to work in multiple cloud shell tabs to set up communication between the pods. Any commands that are executed in a second or third command shell will be denoted in the command's instructions.

Open two Cloud Shell terminals. One to run the kubectl port-forward command, and the other to issue curl commands.

In the 2nd terminal, run this command to set up port-forwarding:

kubectl port-forward monolith 10080:80

Now in the 1st terminal start talking to your pod using curl:

curl http://127.0.0.1:10080

Yes! You got a very friendly "hello" back from your container.

Now use the curl command to see what happens when you hit a secure endpoint:

curl http://127.0.0.1:10080/secure

Uh oh.

Try logging in to get an auth token back from the monolith:

curl -u user http://127.0.0.1:10080/login

At the login prompt, use the super-secret password "password" to login.

Logging in caused a JWT token to print out. Since cloud shell does not handle copying long strings well, create an environment variable for the token.

TOKEN=$(curl http://127.0.0.1:10080/login -u user|jq -r '.token')

Enter the super-secret password "password" again when prompted for the host password.

Use this command to copy and then use the token to hit the secure endpoint with curl:

curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:10080/secure

At this point you should get a response back from our application, letting us know everything is right in the world again.

Use the kubectl logs command to view the logs for the monolith Pod.

kubectl logs monolith

Open a 3rd terminal and use the -f flag to get a stream of the logs happening in real-time:

kubectl logs -f monolith

Now if you use curl in the 1st terminal to interact with the monolith, you can see the logs updating (in the 3rd terminal):

curl http://127.0.0.1:10080

Use the kubectl exec command to run an interactive shell inside the Monolith Pod. This can come in handy when you want to troubleshoot from within a container:

kubectl exec monolith --stdin --tty -c monolith /bin/sh

For example, once we have a shell into the monolith container we can test external connectivity using the ping command:

ping -c 3 google.com

Be sure to log out when you're done with this interactive shell.

exit

As you can see, interacting with pods is as easy as using the kubectl command. If you need to hit a container remotely, or get a login shell, Kubernetes provides everything you need to get up and going.

Services
Pods aren't meant to be persistent. They can be stopped or started for many reasons - like failed liveness or readiness checks - and this leads to a problem:

What happens if you want to communicate with a set of Pods? When they get restarted they might have a different IP address.

That's where Services come in. Services provide stable endpoints for Pods.


