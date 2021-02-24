# Cloud Orchestrate

## Table of contents

* [Introduction](#Introduction)
* [Deploying the environment][env]
* [Deploying core infrastructure][core]
* [The Cloud Orchestrate workflow][orch]
* [Next steps][next]

# Introduction

Virtual workstations are the central component to a cloud-native production environment. But creating, assigning, and managing the environment to run these high-powered, graphics workstations can be challenging if you don't have the right tools in place.

This tutorial will help you plan, deploy, and manage an entire cloud-based infrastructure for creating and managing a virtual production environment.

This solution is aimed at content creators, game developers, visual effects artists, architects, engineers, or anyone who wants to run high powered, graphics-intensive workloads on the cloud.

## Objectives
- Create a Compute Engine instance to use as a stateful deployment environment.
- Install Cloud Orchestrate into your project environment.
- Register your project with Cloud Orchestrate.
- Deploy the Teradici Cloud Access Manager (CAM) environment using Cloud Orchestrate, including:
- An Active Directory Domain Controller.
- One or more Cloud Connectors to act as traffic gateways.
- A Global Load Balancer to provide a single access point for workstation users.
- Build a default Windows image to use in your workstations.
- Create a Cloud Orchestrate workstation template.
- Create and assign a virtual workstation to a user.
- Log into this virtual workstation to validate performance and behavior.

## Architecture

This tutorial will deploy an architecture similar to the following diagram:

![Diagram of Cloud Orchestrate deployment](./images/cloud-orchestrate-diagram.png)

There are a few minor components not shown such as Cloud DNS, Firewall Rules, and Cloud Routers that all get created automatically as part of the overall deployment.

## Before you begin

For this tutorial, start with a new Google Cloud project. Existing projects may have conflicting network configurations with overlapping IP ranges or firewall rule conflicts.  

This tutorial uses `gcloud` commands, which you can run from a [Cloud Shell](https://cloud.google.com/shell/docs/starting-cloud-shell) instance launched from the [Cloud Console](https://console.cloud.google.com/). If you want to use `gcloud` on your local workstation, install the [Cloud SDK](https://cloud.google.com/sdk/docs).  

Before you can use Cloud Orchestrate, you need to set up a Google Cloud project and enable the Compute Engine API for that project.

1.  In the Cloud Console, on the [project selector page](https://console.cloud.google.com/projectselector2/home/dashboard), select or create a Cloud project.

1.  Make sure that billing is enabled for your Google Cloud project. [Learn how to confirm billing is enabled for your project](https://cloud.google.com/billing/docs/how-to/modify-project).

1.  Enable the Compute Engine API. You can do this in one of a few ways:

    - Navigate to the [Compute Engine](https://console.cloud.google.com/compute) section of the Console.
    - Enable directly from the [Console](https://console.cloud.google.com/flows/enableapi?apiid=compute_component).

1.  Your project will need enough resource [quota](https://console.cloud.google.com/iam-admin/quotas) to create the basic infrastructure: between 20 and 30 vCPUs in a region of your choice as well as at least 1 [visualization-capable GPU](https://cloud.google.com/compute/docs/gpus#gpu-virtual-workstations). On creation, most projects will be assigned the small amount of resource quota required for this tutorial.

    1.  Your project will need quota for [virtual workstation GPUs](https://cloud.google.com/compute/docs/gpus#gpu-virtual-workstations) in your selected [zone](https://cloud.google.com/compute/docs/gpus#gpus-list). You can get a listing of GPU availability using the `gcloud compute accelerator-types list` command.

1.  Make sure you have access to [cam.teradici.com](https://cam.teradici.com/), as well as CAS licenses issued by Teradici.

---

### Next step: [Deploying the environment][env]

[env]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-the-environment
[core]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Deploying-core-infrastructure
[orch]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/The-Cloud-Orchestrate-workflow
[next]: https://github.com/GoogleCloudPlatform/solutions-cloud-orchestrate/wiki/Next-steps
