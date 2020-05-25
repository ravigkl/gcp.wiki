#Sample Deployment Exercise on Google Cloud
[Sample Deployment Application](https://console.cloud.google.com/marketplace/details/click-to-deploy-images/anthos-sample-deployment?_ga=2.147156528.682592231.1590371582-563297165.1589681619)

Estimated costs: $431.40/month

Anthos lets you build and manage modern applications on Google Cloud, existing on-premises environments, or public cloud environments. Anthos helps accelerate application development and strategically enables your business with transformational technologies such as service mesh, containers, and microservices.

The Anthos Sample Deployment lets you try Anthos on Google Cloud. It creates an Anthos test environment that includes two clusters pre-configured with Anthos features and a sample application. After the deployment is completed, an associated tutorial guides you through using Anthos on Google Cloud.

The Anthos Sample Deployment is a first-time experience with Anthos on Google Cloud for new projects only. It is not for production use, its components are not upgradeable, and the deployment should be short-lived (30 days). We recommend that you delete your deployment after you complete the Anthos Sample Deployment tutorial.


## Create a Service Account having following roles
This will create a new Service Account with the following roles:
- roles/cloudtrace.agent
- roles/container.admin
- roles/gkehub.admin
- roles/iam.workloadIdentityUser
- roles/iam.serviceAccountAdmin
- roles/logging.configWriter
- roles/logging.logWriter
- roles/meshconfig.admin
- roles/meshtelemetry.reporter
- roles/monitoring.metricWriter
- roles/resourcemanager.projectIamAdmin
- roles/runtimeconfig.admin
- roles/source.admin

