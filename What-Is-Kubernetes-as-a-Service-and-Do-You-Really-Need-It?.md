![](https://d33wubrfki0l68.cloudfront.net/152c845f25df8e69dd24dd7b0836a289747e258a/4a1d2/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg)

Kubernetes is an open-source platform that you can use to orchestrate container deployments. This platform was created by Google to containers on an enterprise scale and is the most widely adopted container orchestration tool. 

Kubernetes includes features for:

* Load balancing
* Service discovery
* Storage management
* Automated rollbacks
* Self-healing
* Secrets and configuration management 

In this article, you’ll learn what is Kubernetes as a Service (KaaS), why it is now a widely popular service, and which companies provide KaaS. 

## Why Is Kubernetes So Popular?
Kubernetes’ popularity is due in large part to the increasing need for container orchestration, driven by an increase in cloud-native applications and [microservices](https://medium.com/hashmapinc/the-what-why-and-how-of-a-microservices-architecture-4179579423a9). Kubernetes meets this need and provides the following benefits:

* Greater efficiency—Kubernetes provides centralized, scalable, automated orchestration of your containers. It enables you to scale deployments as needed and can ensure your services remain highly-available. This enables you to optimize your resource use and reduce downtime.
* Cost efficiency—containers are lightweight and require fewer CPU and memory resources than VMs. This lighter demand makes containers cheaper to run. Additionally, since Kubernetes is open-source, organizations can avoid costly issues such as expensive licensing or support fees.
* Flexibility—you can run Kubernetes in any on-premise or cloud environment, including Google Cloud, Azure, or AWS. This flexibility supports easier migration of applications and workloads and helps you avoid issues of vendor lock-in.
* Managed options—all major cloud providers, and some third-party vendors offered managed Kubernetes services. These services enable you to quickly and easily deploy while leaving the maintenance and configuration to experts.

## What Is Kubernetes as a Service (KaaS)?
KaaS is also known as managed Kubernetes. In KaaS, third-party vendors manage some or all of the set-up, operation, and maintenance of your Kubernetes deployments. These deployments may be hosted on your own resources, on secondary cloud services, or by the vendor themselves. 

Kubernetes is feature-rich and can provide significant benefits but is notoriously difficult to configure, deploy, and maintain. Also, although the Kubernetes community is robust and typically helpful, support is voluntary not dedicated. KaaS can fill this gap by providing dedicated support for your specific needs and issues.
Why Use a Managed Kubernetes Service?
There are a variety of reasons you might choose to use managed Kubernetes rather than deploying on your own. The two most compelling come down to priorities and ease of use.

**Improving Business Processes**
Kubernetes on its own is unlikely to improve your business processes. However, the faster development and greater availability of services it facilitates can. For many who are using Kubernetes, the end result is the key aspect, not who manages the platform or how. Additionally, many organizations do not have the in-house expertise needed to deploy and manage Kubernetes.

For these organizations, managed solutions can be ideal. The organization still gains the desired benefits without the additional responsibility involved in set and deployment. This hand-off of responsibility can be especially beneficial for start-ups, who may not have the time or staffing needed to manage a deployment.

**Simplifying Open-Source**
Managed Kubernetes services allow reliable, turnkey operation of the open-source platform. This is similar to how proprietary software works and is more realistic for many organizations. 

Running Kubernetes on your own requires the addition of many other tools and processes which can create too large of a burden for organizations. For example, logging, monitoring, and message queuing tools. Managed solutions remove the responsibility for these additional tools and enable you to focus on using container deployments immediately.

## Top Kubernetes as a Service Solutions
Once you have decided that managed Kubernetes is the route for you, you need to decide on a provider. There are a variety of options available to you, depending on how you plan to host your deployment and what aspects you want managed. Below are some of the most popular options.
### Google Kubernetes Engine (GKE)
[GKE](https://cloud.google.com/kubernetes-engine) is a fully managed service you can use in Google Cloud, on-premise, or in hybrid configurations. It includes features for deployment, management, monitoring, and auto-updating. It includes access to pre-built container images for Google-built applications and services via the Google Cloud Marketplace.
Amazon Elastic Kubernetes Service (EKS)
[EKS](https://aws.amazon.com/eks/) is a fully managed service for deployments on Amazon Web Services (AWS). It enables you to run Kubernetes in multiple availability zones with AWS managed infrastructure. You can integrate EKS with your existing services for easier use, including IAM, App Mesh, and CloudTrail.
### Azure Kubernetes Service (AKS)
[AKS](https://azure.microsoft.com/en-in/services/kubernetes-service/) is a fully managed service that you can use to deploy Kubernetes in Azure Cloud, Azure Stack, or on Internet of Things (IoT) devices. It integrates with Azure Dev Spaces, Visual Studio Code, Azure DevOps, and Azure Monitor for easy CI/CD set up. You can operate AKS through web console, command-line tools, Azure Resource Manager, or external tools like Terraform.
### Platform9
[Platform9](https://platform9.com/managed-kubernetes/) is a fully managed service that you can use on-premise or in public or private clouds. It includes a 99.9% service level agreement and 24/7 monitoring services for guaranteed high availability. You can control the service from a unified console that includes pre-built dashboards for easy visibility.

Conclusion
Kubernetes as a Service (KaaS) is a managed service offered by third party vendors. A KaaS provides you with features for improved and fast Kubernetes orchestration management. It is typically recommended for high-scale, enterprise-level operations that deploy, run, and manage more than tens of thousands of containers. Each vendor offers different management modules and approaches, so be sure to research in advance and find the one that suits your needs. 

