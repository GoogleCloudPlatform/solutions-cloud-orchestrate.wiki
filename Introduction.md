# Cloud Orchestrate reference guide

Virtual workstations are the central component to a cloud-native production environment. But creating, assigning, and managing the environment to run these high-powered, graphics workstations can be challenging if you don't have the right tools in place.  
This tutorial will help you plan, deploy, and manage an entire cloud-based infrastructure for creating and managing a virtual production environment.  
This solution is aimed at content creators, game developers, visual effects artists, architects, engineers, or anyone who wants to run high powered, graphics-intensive workloads on the cloud.

## Objectives

-  Create a Compute Engine instance to use as a stateful deployment environment.
-  Install Cloud Orchestrate into your project environment.
-  Register your project with Cloud Orchestrate.
-  Deploy the Teradici Cloud Access Manager (CAM) environment using Cloud Orchestrate, including:
   -  An Active Directory Domain Controller.
   -  One or more Cloud Connectors to act as traffic gateways.
   -  A Global Load Balancer to provide a single access point for workstation users.

-  Build a default Windows image to use in your workstations.
-  Create a Cloud Orchestrate workstation template.
-  Create and assign a virtual workstation to a user.
-  Log into this virtual workstation to validate performance and behavior.