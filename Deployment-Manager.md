# Launch a service using an infrastructure orchestration tool called Deployment Manager and monitor the service using Cloud Monitoring.

In Cloud Monitoring, you set up basic black box monitoring with a Cloud Monitoring dashboard and establish an Uptime Check (alert notification) to trigger incident response.

More specifically, you:

Install and configure an advanced deployment using Deployment Manager sample templates.
Enable Cloud Monitoring.
Configure Cloud Monitoring Uptime Checks and notifications.
Configure a Cloud Monitoring dashboard with two charts, one showing CPU usage and the other ingress traffic.
Perform a load test and simulate a service outage.
Cloud Monitoring provides visibility into the performance, uptime, and overall health of cloud-powered applications.It collects metrics, events, and metadata from Google Cloud, Amazon Web Services, hosted uptime probes, application instrumentation, and a variety of common application components including Cassandra, Nginx, Apache Web Server, Elasticsearch, and many others. Cloud Monitoring ingests that data and generates insights via dashboards, charts, and alerts. Cloud Monitoring alerting helps you collaborate by integrating with Slack, PagerDuty, HipChat, Campfire, and more.


## Objectives

* Launch a cloud service from a collection of templates.

* Configure basic black box monitoring of an application.

* Create an uptime check to recognize a loss of service.

* Establish an alerting policy to trigger incident response procedures.

* Create and configure a dashboard with dynamically updated charts.

* Test the monitoring and alerting regimen by applying a load to the service.

* Test the monitoring and alerting regimen by simulating a service outage.

## Get Active Account Name
`gcloud auth list`

## Project ID
`gcloud config list project`

#Create a Virtual Environment
`sudo apt-get update`
`sudo apt-get install virtualenv`
`virtualenv -p python3 venv`
###Activate Virtual Environment
`source venv/bin/activate`

## Clone the Deployment Manager Sample Templates
Google provides a robust set of sample Deployment Manager templates that you can learn from and build upon.

To clone the repository, enter the following commands in Cloud Shell Command Line to create a directory to hold the Deployment Manager sample templates.

`mkdir ~/dmsamples`
`cd ~/dmsamples`
`git clone https://github.com/GoogleCloudPlatform/deploymentmanager-samples.git`

## Explore the Sample Files

`cd ~/dmsamples/deploymentmanager-samples/examples/v2`
`cd nodejs/python`

