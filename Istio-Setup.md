Overview
Istio is an open source framework for connecting, securing, and managing microservices. It can be used with any services, including but not limited to services that are hosted in a Kubernetes cluster. Istio lets you create a network of deployed services with load balancing, service-to-service authentication, monitoring, and more, without requiring any changes in service code.

You add Istio support to services by deploying a special Envoy sidecar proxy to each of your application's pods in your environment. Sidecar means that it gets deployed alongside your application, and your application interacts with the outside world, both ingress and egress, through the Envoy Proxy. Developers of applications can take advantage of the communication and networking enhancements provided by Envoy - like client-side load balancing, circuit breakers, logging, mTLS, etc. - without additional coding, and without finding the libraries in the language of choice.

As one example - in reliable distributed systems, it's common for a system to want to retry a request after a failure, possibly with an exponential backoff delay. There are libraries for Java, Golang and NodeJS that do this. However, employing them within the app means each different app will need to solve that problem independently. The Istio sidecar could do this for the app, automatically.

Because of the proximity of the sidecar to the application, there's no significant latency when communicating between them.

Istio on GKE Add-On
Istio on GKE is an add-on for GKE that lets you quickly create a cluster with all the components you need to create and run an Istio service mesh, in a single step. Once installed, your Istio control plane components are automatically kept up-to-date, with no need for you to worry about upgrading to new versions. You can also use the add-on to install Istio on an existing cluster.

For more information about the Istio on GKE Add-On, see the Istio on GKE documentation. You can learn which Istio core components are installed with the Add-On, and how the Istio lifecycle is managed as part of the GKE upgrade process.

Objectives
In this lab, you learn how to perform the following tasks:

Provision a cluster on Google Kubernetes Engine (GKE)

Install and configure the Istio on GKE Add-On, which includes the Istio control-plane and a method to deploy Envoy proxies as sidecars

Deploy Bookinfo, an Istio-enabled multi-service application

Enable external access using an Istio Ingress Gateway

Use the Bookinfo application

Task 0. Lab Setup
In this task, you use Qwiklabs and perform initialization steps for your lab.

Access Qwiklabs
For each lab, you get a new GCP project and set of resources for a fixed time at no cost.

Make sure you signed into Qwiklabs using an incognito window.

Note the lab's access time (for example, img/time.png and make sure you can finish in that time block.

There is no pause feature. You can restart if needed, but you have to start at the beginning.

When ready, click img/start_lab.png.

Note your lab credentials. You will use them to sign in to Cloud Platform Console. img/open_google_console.png

Click Open Google Console.

Click Use another account and copy/paste credentials for this lab into the prompts.

If you use other credentials, you'll get errors or incur charges.

Accept the terms and skip the recovery resource page.
Do not click End Lab unless you are finished with the lab or want to restart it. This clears your work and removes the project.

After you complete the initial sign-in steps, the project dashboard appears.

GCP Project Dashboard

Click Select a project, highlight your GCP Project ID, and click OPEN to select your project.

Activate Google Cloud Shell
Google Cloud Shell is a virtual machine that is loaded with development tools. It offers a persistent 5GB home directory and runs on the Google Cloud. Google Cloud Shell provides command-line access to your GCP resources.

In GCP console, on the top right toolbar, click the Open Cloud Shell button.

Cloud Shell icon

Click Continue. cloudshell_continue.png

It takes a few moments to provision and connect to the environment. When you are connected, you are already authenticated, and the project is set to your PROJECT_ID. For example:

Cloud Shell Terminal

gcloud is the command-line tool for Google Cloud Platform. It comes pre-installed on Cloud Shell and supports tab-completion.

You can list the active account name with this command:

gcloud auth list

Output:

Credentialed accounts:
 - <myaccount>@<mydomain>.com (active)
Example output:

Credentialed accounts:
 - google1623327_student@qwiklabs.net
You can list the project ID with this command:

gcloud config list project

Output:

[core]
project = <project_ID>
Example output:

[core]
project = qwiklabs-gcp-44776a13dea667a6
Full documentation of gcloud is available on Google Cloud gcloud Overview .
Task 1. Install and configure a cluster with the Istio on GKE Add-On
In this lab, you'll use a Google Kubernetes Engine (GKE) cluster named central, in the us-central1 region.

In this task, you:

Deploy the central cluster on GKE using Cloud Shell.

Deploy a service mesh using the Istio on GKE add-on.

Use Cloud Shell to deploy your GKE cluster with Istio
Set environment variables for the zone and cluster name.

export CLUSTER_NAME=central
export CLUSTER_ZONE=us-central1-b
export CLUSTER_VERSION=latest

In Cloud Shell, create your GKE cluster, using the Istio on GKE add-on.

gcloud beta container clusters create $CLUSTER_NAME \
    --zone $CLUSTER_ZONE --num-nodes 4 \
    --machine-type "n1-standard-2" --image-type "COS" \
    --cluster-version=$CLUSTER_VERSION \
    --enable-stackdriver-kubernetes \
    --scopes "gke-default","compute-rw" \
    --enable-autoscaling --min-nodes 4 --max-nodes 8 \
    --enable-basic-auth \
    --addons=Istio --istio-config=auth=MTLS_STRICT

This command creates a cluster in a single zone, with 4 nodes, that can scale up to 8 nodes. The nodes are in the default vpc network. Cloud Kubernetes Engine Monitoring is enabled, which you will see later.

The new cluster (central) takes several minutes to deploy. You can review your cluster, when deployment is complete, from the Navigation menu (Navigation menu)\ > Kubernetes Engine > Clusters.

Kubernetes Clusters

In Cloud Shell, configure kubectl command line access by running:

export GCLOUD_PROJECT=$(gcloud config get-value project)

gcloud container clusters get-credentials $CLUSTER_NAME \
    --zone $CLUSTER_ZONE --project $GCLOUD_PROJECT

Grant admin permissions in the cluster to the current gcloud user:

kubectl create clusterrolebinding cluster-admin-binding \
    --clusterrole=cluster-admin \
    --user=$(gcloud config get-value core/account)

Output (do not copy)

clusterrolebinding.rbac.authorization.k8s.io/cluster-admin-binding created

Although you can run the demo app without granting cluster admin permissions, the permissions are required if you want to access telemetry data and other Istio features.

Verify installation
Check that your cluster is up and running.

gcloud container clusters list

Output (do not copy)

NAME     LOCATION       MASTER_VERSION  MASTER_IP       MACHINE_TYPE    NODE_VERSION   NUM_NODES  STATUS
central  us-central1-b  1.15.9-gke.24   35.222.121.140  n1-standard-2   1.15.9-gke.24  4          RUNNING

Ensure the following Kubernetes services are deployed: istio-citadel, istio-galley, istio-pilot, istio-ingressgateway, istio-policy, istio-sidecar-injector, and istio-telemetry. You'll also see other deployed services.

kubectl get service -n istio-system

Output (do not copy)

NAME                     TYPE           CLUSTER-IP      EXTERNAL-IP
istio-citadel            ClusterIP      10.107.6.31     <none>
istio-galley             ClusterIP      10.107.8.221    <none>
istio-ingressgateway     LoadBalancer   10.107.15.123   104.154.143.236
istio-pilot              ClusterIP      10.107.11.143   <none>
istio-policy             ClusterIP      10.107.11.129   <none>
istio-sidecar-injector   ClusterIP      10.107.9.73     <none>
istio-telemetry          ClusterIP      10.107.2.117    <none>
promsd                   ClusterIP      10.107.12.154   <none>

Ensure the corresponding Kubernetes pods are deployed and all containers are up and running: istio-pilot-, istio-galley-, istio-policy-, istio-telemetry-, istio-ingressgateway-, istio-sidecar-injector-, and istio-citadel-*.

kubectl get pods -n istio-system

Output (do not copy)

NAME                                      READY   STATUS
istio-citadel-859cbd6bc7-2pzrn            1/1     Running
istio-cleanup-secrets-1.1.7-k9hs5         0/1     Completed
istio-galley-5bb66455f9-d6nf2             1/1     Running
istio-ingressgateway-584bf5d5c-9rqsr      1/1     Running
istio-init-crd-10-m9wrk                   0/1     Completed
istio-init-crd-11-thwk7                   0/1     Completed
istio-pilot-8df95498f-tb9xd               2/2     Running
istio-policy-fbd9ff79b-b7drb              2/2     Running
istio-security-post-install-1.1.7-rprww   0/1     Completed
istio-sidecar-injector-94c485dbb-vdqgh    1/1     Running
istio-telemetry-67f966545b-x2xcl          2/2     Running
promsd-76f8d4cff8-jg884                   2/2     Running

Task 2. Deploy Bookinfo, an Istio-enabled multi-service application
In this task, you enable the istioctl tool, set up the Bookinfo sample microservices application, and explore the app.

Download and configure istioctl
Use Cloud Shell to download and extract the Istio release, with the istioctl tool, and sample code.

export LAB_DIR=$HOME/bookinfo-lab
export ISTIO_VERSION=1.2.2

mkdir $LAB_DIR
cd $LAB_DIR

curl -L https://git.io/getLatestIstio | ISTIO_VERSION=$ISTIO_VERSION sh -

The installation directory contains the following files which we'll use:

Sample applications in samples/.
The istioctl client binary in the bin/ directory. Similar to kubectl for Kubernetes, this is the tool used to manage Istio, including network routing and security policies.
The istio.VERSION configuration file.
Make the Istio tools visible to your environment, by adding bin to your PATH.

cd ./istio-*

export PATH=$PWD/bin:$PATH

Verify istioctl works:

istioctl version

Output (do not copy)

client version: 1.2.2
citadel version: ...
galley version: ...
ingressgateway version: ...
pilot version: ...
policy version: ...
sidecar-injector version: ...
telemetry version: ...

Deploy the Bookinfo application
Bookinfo Overview
Now that Istio is configured and verified, you can deploy one of the sample applications provided with the installation — BookInfo. This is a simple mock bookstore application made up of four microservices - all managed using Istio. Each microservice is written in a different language, to demonstrate how you can use Istio in a multi-language environment, without any changes to code.

The microservices are:

productpage: calls the details and reviews microservices to populate the page.
details: contains book information.
reviews: contains book reviews. It also calls the ratings microservice.
ratings: contains book ranking information that accompanies a book review.
There are 3 versions of the reviews microservice:

Reviews v1 doesn't call the ratings service.
Reviews v2 calls the ratings service, and displays each rating as 1 - 5 black stars.
Reviews v3 calls the ratings service, and displays each rating as 1 - 5 red stars.
The end-to-end architecture of the application looks like this:

Bookinfo Architecture

You can find the source code and all the other files used in this example in your Istio samples/bookinfo directory.

Deploy Bookinfo
Look at the .yaml which describes the bookInfo application:

cat samples/bookinfo/platform/kube/bookinfo.yaml

Look for containers to see that each Deployment, has one container, for each version of each service in the Bookinfo application.

Look at the same .yaml with Istio proxy sidecars injected using istioctl:

istioctl kube-inject -f samples/bookinfo/platform/kube/bookinfo.yaml

Now, when you scroll up, and look for containers, you can see extra configuration describing the proxy sidecar containers that will be deployed.

istioctl kube-inject takes a Kubernetes YAML file as input, and outputs a version of that YAML which includes the Istio proxy.

You can look at one of the Deployments in the output from istio kube-inject. It includes a second container, the Istio sidecar, along with all the configuration necessary.

In Cloud Shell, use the following command to inject the proxy sidecar along with each application Pod that is deployed.

kubectl apply -f <(istioctl kube-inject -f samples/bookinfo/platform/kube/bookinfo.yaml)

Istio uses an extended version of the open-source Envoy proxy, a high-performance proxy developed in C++, to mediate all inbound and outbound traffic for all services in the service mesh.

Istio leverages Envoy's many built-in features including dynamic service discovery, load balancing, TLS termination, HTTP/2 & gRPC proxying, circuit breakers, health checks, staged rollouts with %-based traffic split, fault injection, and rich metrics.

Output (do not copy)

service/details created
deployment.extensions/details-v1 created
service/ratings created
deployment.extensions/ratings-v1 created
service/reviews created
deployment.extensions/reviews-v1 created
deployment.extensions/reviews-v2 created
deployment.extensions/reviews-v3 created
service/productpage created
deployment.extensions/productpage-v1 created

Automatic sidecar injection can be enabled by labeling the namespace hosting the application with istio-injection=enabled, using a command like:

kubectl label namespace default istio-injection=enabled

Enable external access using an Istio Ingress Gateway
Now that the Bookinfo services are up and running, you need to make the application accessible from outside of your Kubernetes cluster, e.g. from a browser. An Istio Gateway is used for this purpose.

Look at the .yaml which describes the configuration for the application ingress gateway:

cat samples/bookinfo/networking/bookinfo-gateway.yaml
Look for the Gateway and VirtualService mesh resources which get deployed. The Gateway exposes services to users outside the service mesh, and allows Istio features such as monitoring and route rules to be applied to traffic entering the cluster.

Configure the ingress gateway for the application, which exposes an external IP you will use later:

kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml

Output (do not copy)

gateway.networking.istio.io/bookinfo-gateway created
virtualservice.networking.istio.io/bookinfo created

Verify the Bookinfo deployments
Confirm that the application has been deployed correctly, review services, pods, and the ingress gateway:

kubectl get services

Output (do not copy)

NAME                       CLUSTER-IP   EXTERNAL-IP   PORT(S)
details                    10.0.0.31    <none>        9080/TCP
kubernetes                 10.0.0.1     <none>        443/TCP
productpage                10.0.0.120   <none>        9080/TCP
ratings                    10.0.0.15    <none>        9080/TCP
reviews                    10.0.0.170   <none>        9080/TCP

Review running application pods:

kubectl get pods

Output (do not copy)

NAME                              READY     STATUS
details-v1-1520924117-48z17       2/2       Running
productpage-v1-560495357-jk1lz    2/2       Running
ratings-v1-734492171-rnr5l        2/2       Running
reviews-v1-874083890-f0qf0        2/2       Running
reviews-v2-1343845940-b34q5       2/2       Running
reviews-v3-1813607990-8ch52       2/2       Running

You may need to re-run this command until you see that all six pods are in Running status.

Note: See how each pod has two containers? That's the application container and the Istio proxy sidecar.

Confirm that the Bookinfo application is running by sending a curl request to it from some pod, within the cluster, for example from ratings:

kubectl exec -it $(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}') \
    -c ratings -- curl productpage:9080/productpage | grep -o "<title>.*</title>"

Output (do not copy)

<title>Simple Bookstore App</title>

Confirm the ingress gateway has been created:

kubectl get gateway

Output (do not copy)

NAME               AGE
bookinfo-gateway   20m

Get the external IP address of the ingress gateway:

kubectl get svc istio-ingressgateway -n istio-system

Output (do not copy)

NAME                   TYPE           CLUSTER-IP      EXTERNAL-IP
istio-ingressgateway   LoadBalancer   10.107.15.123   104.154.143.236

In this example, the external IP of the ingress gateway is 104.154.143.236.

Store the external IP from your output in an environmental variable named GATEWAY_URL.

Warning: Use your output IP and not the 104.154.143.236 example given above.

export GATEWAY_URL=[EXTERNAL-IP]

Check that the Bookinfo app is running by sending a curl request to it from outside the cluster:

curl -I http://${GATEWAY_URL}/productpage

Output (do not copy)

HTTP/1.1 200 OK
content-type: text/html; charset=utf-8
content-length: 4415
server: istio-envoy
...

Task 3. Use the Bookinfo application
Congratulations! You have deployed an Istio-enabled application. Next, let's see the BookInfo application in action.

Point your browser to http://[$GATEWAY_URL]/productpage to see the BookInfo web page. Don't forget to replace [$GATEWAY_URL] with your working external IP address.

Bookinfo Product Page

Refresh the page several times.

Notice how you see three different versions of reviews, since we have not yet used Istio to control the version routing.

There are three different book review services being called in a round-robin style:

no stars
black stars
red stars.
Switching among the three is normal Kubernetes routing/balancing behavior.

Review
In this lab, you installed and configured a service mesh using the Istio on GKE Add-On. Then you deployed the Bookinfo microservices application enabled for Istio, and you used Bookinfo.

Next Steps
Review more Bookinfo Application sample details.