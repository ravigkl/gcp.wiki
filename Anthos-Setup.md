$gcloud auth list
$git clone -b workshop-v1 https://github.com/GoogleCloudPlatform/anthos-workshop.git anthos-workshop

Run a script that connects Cloud Shell to your clusters
The bootstrap script performs the following tasks:

Installs the kubectx command-line interface (CLI) tools

Installs the kops CLI tool

Updates firewall rules for this Cloud Shell to access the clusters

Run the connect script.

source ./common/connect-kops-remote.sh

The remote cluster that is created will be left detached from Anthos at this time. In the next section, you access the cluster and register it with GKE Hub.

In this task, you enabled remote cluster APIs, installed tools to Cloud Shell including kubectx and istioctl, and established credentials to access central and remote clusters.

AHYBRID020 Managing Hybrid Clusters using Kubernetes Engine
1 hour 45 minutes
1 Credit
Rate Lab
Note: Use of Anthos components requires a license and subscription. This lab has been provisioned with a trial license.

Contact your Google Cloud account team for more information on subscriptions.

Overview
Welcome to Anthos!

Anthos Hybrid Ecosystem

Kubernetes is the de-facto standard for container orchestration, and Google Kubernetes Engine (GKE) is a leader in the field of managed Kubernetes offerings. In 2018, Google brought Kubernetes to data centers with a new offering called GKE On-Prem, a certified and managed extension of the cloud-based GKE platform.

Responding to significant early successes and listening to customer needs, Google has expanded its efforts to enable your modernization effort.

Anthos is a modern application management platform announced by Google at Next '19. Anthos provides the tools and technology you need for modern, hybrid, and multi-cloud solutions, all built on the foundations of GKE. Anthos enables several features, including:

Infrastructure provisioning in both cloud and on-premises.

Infrastructure management tooling, security, policies and compliance solutions.

Streamlined application development, service discovery and telemetry, service management, and workload migration from on-premises to cloud.

Objectives
Lab Architecture
Lab Architecture

In this lab, you will learn how to perform the following tasks:

Understand an installed multi-cluster Kubernetes environment

Use GKE Hub to authenticate and register a remote Kubernetes cluster using GKE Connect

Add metadata for the remote cluster

Review GKE clusters, remote and on Google Cloud, with GKE Dashboard

Review workloads running in multiple locations across all your clusters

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

Click Select a project, highlight your Google Cloud Project ID, and click OPEN to select your project.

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
Task 1. Understand an installed multi-cluster Kubernetes environment
In this task, you will:

Review the clusters used in this lab

Enable the necessary APIs

Download lab files from a GitHub repo

Run a bootstrap script that installs tools needed to work with the clusters

Review the clusters used in this lab
Lab Architecture

In this lab you will use two Kubernetes clusters:

A GKE cluster, named central, in the us-central1 region.

A remote Kubernetes cluster, named remote. This cluster connects to Anthos in the same way a GKE On-Prem cluster, or a cluster on another cloud provider, would connect to Anthos. To avoid installing a VMware environment for this lab, the remote cluster runs on Google Compute Engine,

Enable the necessary APIs
To access some of the resource types within Google Cloud, you first need to enable a few APIs. These are enabled automatically when you first access a service through the UI or command line. To simplify the process, and reduce user prompts, you explicitly enable the APIs needed.

In Cloud Shell, enable the APIs:

gcloud services enable \
    cloudresourcemanager.googleapis.com \
    container.googleapis.com \
    gkeconnect.googleapis.com \
    gkehub.googleapis.com \
    serviceusage.googleapis.com \
    anthos.googleapis.com

Output (do not copy)

Operation "operations/acf.e33064b2-43fc-43dc-9ec6-ad28658a338d" finished successfully.

Warning: An error occurs when executing this step if Anthos API access is not properly enabled.

You can confirm any specific APIs are enabled by navigating to APIs & Services in the Cloud Console Navigation menu (Navigation menu ).

Download lab files from a GitHub repo
From Cloud Shell, clone the lab repo.

git clone -b workshop-v1 https://github.com/GoogleCloudPlatform/anthos-workshop.git anthos-workshop

cd anthos-workshop

Run a script that connects Cloud Shell to your clusters
The bootstrap script performs the following tasks:

Installs the kubectx command-line interface (CLI) tools

Installs the kops CLI tool

Updates firewall rules for this Cloud Shell to access the clusters

Run the connect script.

source ./common/connect-kops-remote.sh

The remote cluster that is created will be left detached from Anthos at this time. In the next section, you access the cluster and register it with GKE Hub.

In this task, you enabled remote cluster APIs, installed tools to Cloud Shell including kubectx and istioctl, and established credentials to access central and remote clusters.

Task 2. Use GKE Hub to authenticate and register a remote Kubernetes cluster using GKE Connect
GKE Hub Connect

GKE Hub is a centralized dashboard that allows you to view and manage all of your Kubernetes clusters from one central location. Clusters can be located within Google Cloud, on other cloud vendors, or on-premises.

The mechanism that enables this centralized management is a standard Pod deployed to your clusters called the GKE Connect agent. The agent is responsible for reaching out to the GKE Hub APIs, listening for commands, and providing updates.

GKE Hub requires that the Pods in your cluster are able to reach www.googleapis.com and gkeconnect.googleapis.com, either directly or through a configured proxy server.

In this task, you will:

Review the existing clusters in Cloud Console

Check on the remote cluster using kubectl

Use a Google Cloud service account to create a private key file

Install Connect Agent on remote cluster

Create a Kubernetes Service Account (KSA)

Use GKE Hub to register, authenticate, and connect to the remote cluster

Review the existing clusters in Cloud Console
Review existing Kubernetes Clusters in Cloud Console from the Navigation menu (Navigation menu) > Kubernetes Engine > Clusters.

Clusters Central

You will only see a single GKE cluster named central. You will not see any remote clusters yet.

Check on the remote cluster using kubectl
As part of bootstrapping this workshop, a Kubernetes cluster was provisioned on Compute Engine. This simulates a cluster running outside of Google Cloud. The procedure that follows can be applied to any Kubernetes cluster that can access the GKE control plane APIs mentioned earlier.

For example, this works equally well on different cloud vendors' conforming Kubernetes clusters or VMWare-based clusters using the GKE On-Prem binaries.

Switch kubectl context to remote.

Note: kubectx is a tool which sets the configuration used by the kubectl command.

kubectx remote

Verify remote cluster is running.

kubectl get nodes

Output (do not copy)

NAME                        STATUS   ROLES    AGE
master-us-central1-a-726m   Ready    master   43m
nodes-lrwl                  Ready    node     43m
nodes-tmbh                  Ready    node     43m

Use a Google Cloud service account to create a private key file
A JSON file containing Google Cloud service account credentials is required to register a cluster. It is recommended that a distinct service account be created for every cluster registration. For labs in Qwiklabs, a service account with a name of format PROJECT-ID@PROJECT-ID.iam.gserviceaccount.com has already been created.

In the following steps, you'll assign the appropriate Cloud IAM roles to the service account, and you'll create a JSON private key containing the service account's credentials.

Grant the service account permission to register clusters.

Assign the gkehub.connect Cloud IAM role to the service account.

export PROJECT=$(gcloud config get-value project)
export GKE_SA_CREDS=$WORK_DIR/anthos-connect-creds.json

gcloud projects add-iam-policy-binding $PROJECT \
    --member="serviceAccount:$PROJECT@$PROJECT.iam.gserviceaccount.com" \
    --role="roles/gkehub.connect"

Output (do not copy)

Updated IAM policy for project [qwiklabs-gcp-xxxxxxxxxx].
bindings:
...
etag: BwWQyH9ObbI=
version: 1

Generate and download a private key to use later.

gcloud iam service-accounts keys create $GKE_SA_CREDS \
  --iam-account=$PROJECT@$PROJECT.iam.gserviceaccount.com \
  --project=$PROJECT

Output (do not copy)

created key [###] of type [json] as [.../anthos-workshop/workdir/anthos-connect-creds.json] for [qwiklabs-gcp-XX@qwiklabs-gcp-XX.iam.gserviceaccount.com]

Install Connect Agent on remote cluster
Connect Agent Connection

Register the remote cluster using gcloud.

This creates a membership, then installs the Connect Agent.

export REMOTE_CLUSTER_NAME="remote"

gcloud container hub memberships register $REMOTE_CLUSTER_NAME \
 --context=$REMOTE_CLUSTER_NAME \
 --service-account-key-file=$GKE_SA_CREDS \
 --project=$PROJECT

Output (do not copy)

Waiting for membership to be created...done.
Created a new membership [...] for the cluster [remote]
Generating the Connect Agent manifest...
Deploying the Connect Agent on cluster [remote] in namespace [gke-connect]...
Deployed the Connect Agent on cluster [remote] in namespace [gke-connect].
Finished registering the cluster [remote] with the Hub.

Note: You can also register remote clusters using the Cloud Console UI with Register Cluster.

Review existing Kubernetes Clusters in Cloud Console from the Navigation menu (Navigation menu) > Kubernetes Engine > Clusters.

You may need to click Refresh.

Clusters Central Remote

Now you see the remote cluster listed, but you need to log in before it's fully connected.

Create a Kubernetes Service Account (KSA)
To finalize the registration and connection, you need to authenticate and log into the remote cluster through the console. Currently, you can authenticate to an external cluster in one of three ways:

Token-based authentication: using a Kubernetes Service Account (KSA) with proper RBAC roles to authenticate (using its Secret as a token).
Basic authentication: using a username and password.
OpenID Connect.
Most Kubernetes clusters with RBAC enabled have basic authentication disabled.

You can use the KSA token method to authenticate to the remote cluster.

Switch kubectl context to remote.

kubectx remote

Create a KSA that you will use to log in.

export KSA=remote-admin-sa
kubectl create serviceaccount $KSA

Output (do not copy)

serviceaccount/remote-admin-sa created

Assign it the cluster-admin ClusterRole.

kubectl create clusterrolebinding ksa-admin-binding \
    --clusterrole cluster-admin \
    --serviceaccount default:$KSA

Output (do not copy)

clusterrolebinding.rbac.authorization.k8s.io/ksa-admin-binding created

Extract the token from its associated Secret.

printf "\n$(kubectl describe secret $KSA | sed -ne 's/^token: *//p')\n\n"

Output (do not copy)

aSB3aWxsIG5vdCB0cnkgdG8gc3RlYWwgc29tZW9uZSBlbHNlcyB0b2tlbiBhZ2FpbgppIHdpbGwgbm90IHRyeSB0byBzdGVhbCBzb21lb25lIGVsc2VzIHRva2VuIGFnYWluCmkgd2lsbCBub3QgdHJ5IHRvIHN0ZWFsIHNvbWVvbmUgZWxzZXMgdG9rZW4gYWdhaW4KaSB3aWxsIG5vdCB0cnkgdG8gc3RlYWwgc29tZW9uZSBlbHNlcyB0b2tlbiBhZ2FpbgppIHdpbGwgbm90IHRyeSB0byBzdGVhbCBzb21lb25lIGVsc2VzIHRva2VuIGFnYWluCmkgd2lsbCBub3QgdHJ5IHRvIHN0ZWFsIHNvbWVvbmUgZWxzZXMgdG9rZW4gYWdhaW4KaSB3aWxsIG5vdCB0cnkgdG8gc3RlYWwgc29tZW9uZSBlbHNlcyB0b2tlbiBhZ2FpbgppIHdpbGwgbm90IHRyeSB0byBzdGVhbCBzb21lb25lIGVsc2VzIHRva2VuIGFnYWluCmkgd2lsbCBub3QgdHJ5IHRvIHN0ZWFsIHNvbWVvbmUgZWxzZXMgdG9rZW4gYWdhaW4K

That is an excerpt from the KSA token.

Copy the value of the token returned to the clipboard.

In Cloud Shell, select the token output by carefully selecting the text, without capturing any trailing spaces.

Important: Using Ctrl+c or Command+c will copy over new line breaks from the display, instead of treating the token as a single line of text.

Simply selecting text in Cloud Shell will put the contents in your clipboard buffer.

Use GKE Hub to register, authenticate, and connect to the remote cluster
Open Kubernetes Clusters in Cloud Console from the Navigation menu (Navigation menu) > Kubernetes Engine > Clusters.

Clusters Central Remote

Click Login.

Note: Logging into the cluster through Cloud Console is specific to the user. If another user logs into the console and has the permissions to view Kubernetes clusters, that user would have to log in to remote with their own credentials.

In this example, you generated a remote-admin-sa KSA with the cluster-admin ClusterRole. Typically, each user would use their own KSA to log into the cluster from Cloud Console.

GKE Connect leverages your end-user credentials and per-user RBAC rules for all actions. Users have scoped access to the resources they expect, and Kubernetes audit logs will continue to function as required.

Fill out Log in to cluster form.

Log in to cluster

Select Token as the authentication method
Paste the token value copied from the previous step to the Token field
Click Login
Kubernetes Clusters in Cloud Console updates on success.

Clusters Green

Confirm that the login is successful.

Task 3. Add metadata for the remote cluster
As a best practice, describe the remote cluster with detailed metadata.

From Kubernetes clusters, click Show Info Panel.

Show Info

Select the checkbox next to the remote cluster.

Checkbox Remote

Click on + Add label to add a key and value.

Add the key location
Provide a value of remote
Info Add Key

Feel free to add more labels as desired, such as key:env, value:prod.

Click Save, then click Hide Info panel.

Info Hide

The Labels column has been updated, and your updates are shown.

Task 4. Review GKE clusters, remote and on Google Cloud, with GKE Dashboard
In this task, you inspect the underlying nodes in your remote cluster.

Review the existing clusters in Cloud Console
Click into the remote cluster details in Cloud Console from the Navigation menu (Navigation menu) > Kubernetes Engine > Clusters.

Remote Cluster

You can see the labels you created and authentication status.

Click to switch to the Nodes tab of Kubernetes cluster details.

Remote Nodes

Click one of the nodes to review Node details.

Remote Node Details

You can see the resources of the nodes (CPU, memory, storage) as well as pods that are running on that node.

Task 5. Review workloads running in multiple locations across all your clusters
In this task, you review workloads across all clusters using GKE Hub (system workloads)

Review the existing workloads in Cloud Console
The Cloud Console has a view which shows aggregates all the workloads running on all your GKE clusters. With Anthos, you can now see the workloads running on all your remote clusters.

Open Kubernetes Workloads in Cloud Console from the Navigation menu (Navigation menu) > Kubernetes Engine > Workloads.

Remove the filter: Is system object: False.

Cluster Workloads

Observe that workloads from both clusters are shown. Notice the GKE Connect Agent is running in remote.

Click on workloads in both clusters.

Cluster Workloads Details

Verify that that the same information is shown for workloads, like kube-dns, that run in both central and in the remote cluster.

Review
In this lab, you used GKE Hub to authenticate and register a non-GKE Kubernetes cluster, set metadata on the cluster, and used GKE Dashboards for cluster and workloads to review information across clusters.

Next Steps
Read more about registering clusters in the GKE On-Prem overview.