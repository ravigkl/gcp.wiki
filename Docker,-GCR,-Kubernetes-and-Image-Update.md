## Account Name
`gcloud auth list`
## Project ID
`gcloud config list project`

## Create Node App
`vi server.js`


var http = require('http');
var handleRequest = function(request, response) {
  response.writeHead(200);
  response.end("Hello World!");
}
var www = http.createServer(handleRequest);
www.listen(8080);
***

:wq


Run Node Server
node server.js
Web preview


Create Docker Container
vi Dockerfile
FROM node:6.9.2
EXPOSE 8080
COPY server.js .
CMD node server.js
:wq

Build the image in GCR, where hello-node is name and v1 is version
docker build -t gcr.io/PROJECT_ID/hello-node:v1 .


Run the Docker Image
docker run -d -p 8080:8080 gcr.io/PROJECT_ID/hello-node:v1
Use Web preview to view the result or use curl
curl http://localhost:8080

Stop Running Container
docker ps
docker stop [container-id]

Now push the working image to the GCR
gcloud auth configure-docker
docker push gcr.io/PROJECT_ID/hello-node:v1


Now create the K8S cluster [which is consist of a K8S master API server and set of worker nodes, the worker nodes are set of compute engine VMs]

Make sure to set the project-id where you want to create the cluster
gcloud config set project PROJECT_ID

Create cluster with 2 n1-standard-1 nodes
gcloud container clusters create hello-world \
                --num-nodes 2 \
                --machine-type n1-standard-1 \
                --zone us-central1-a
				
Note: It is recommended to create the cluster in the same zone as the storage bucket used by the container registry

Create the pod
A Kubernetes pod is a group of containers tied together for administration and networking purposes. It can contain single or multiple containers. 

kubectl create deployment hello-node \
    --image=gcr.io/PROJECT_ID/hello-node:v1
	

View deployment
kubectl get deployments

View pods created

kubectl get pods

Some commands which help in troubleshooting
kubectl cluster-info
kubectl config view
kubectl get eventskubectl logs <pod-name>

Allow external traffic
kubectl expose deployment hello-node --type="LoadBalancer" --port=8080
kubectl get services

Note: The EXTERNAL-IP may take several minutes to become available and visible. If the EXTERNAL-IP is missing, wait a few minutes and run the command again.

You should now be able to reach the service by pointing your browser to this address: http://<EXTERNAL_IP>:8080


Scale up your service
kubectl scale deployment hello-node --replicas=4
kubectl get deployment
kubectl get pods


Rollout upgrade to your service
vi server.js
response.end("Hello Kubernetes World!");
:wq
docker build -t gcr.io/PROJECT_ID/hello-node:v2 .
docker push gcr.io/PROJECT_ID/hello-node:v2
kubectl edit deployment hello-node

Look for Spec > containers > image and change the version number to v2:

# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
***

***

> apiVersion: extensions/v1beta1
> kind: Deployment
> metadata:
>   annotations:
>     deployment.kubernetes.io/revision: "1"
>   creationTimestamp: 2016-03-24T17:55:28Z
>   generation: 3
>   labels:
>     run: hello-node
>   name: hello-node
>   namespace: default
>   resourceVersion: "151017"
>   selfLink: /apis/extensions/v1beta1/namespaces/default/deployments/hello-node
>   uid: 981fe302-f1e9-11e5-9a78-42010af00005
> spec:
>   replicas: 4
>   selector:
>     matchLabels:
>       run: hello-node
>   strategy:
>     rollingUpdate:
>       maxSurge: 1
>       maxUnavailable: 1
>     type: RollingUpdate
>   template:
>     metadata:
>       creationTimestamp: null
>       labels:
>         run: hello-node
>     spec:
>       containers:
>       - image: gcr.io/PROJECT_ID/hello-node:v1 ## Update this line ##
>         imagePullPolicy: IfNotPresent
>         name: hello-node
>         ports:
>         - containerPort: 8080
>           protocol: TCP
>         resources: {}
>         terminationMessagePath: /dev/termination-log
>       dnsPolicy: ClusterFirst
>       restartPolicy: Always
>       securityContext: {}
>       terminationGracePeriodSeconds: 30


:wq

`kubectl get deployments`


