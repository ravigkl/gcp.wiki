# Anthos Requirements for setup and installation
- A Google Cloud project. You might have access to a project if your company already uses Google Cloud. A project is required to use Google Cloud APIs and enable billing.

- An Anthos subscription. Alternatively, a pay as you go billing option is available for Anthos on Google Cloud only. You can find out more about our pricing options in our Pricing guide.

- The Anthos API must be enabled for your project. Enabling this API entitles you to use other Anthos features with the project.

- The GKE clusters that you use with Anthos must be registered to an environ using Connect, even if you're just using Anthos on Google Cloud. Your project's environ provides a unified way to view and manage your clusters and their workloads as part of Anthos, including clusters outside Google Cloud. Anthos charges apply only to your registered clusters.

- The GKE on Google Cloud clusters that you want to use with Anthos must use release channels. Anthos does not support static versions.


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

