# SAP {eic} on SUSE with SUSE Virtualization

## Introduction

This guide describes how to prepare your infrastructure for the installation of {eic} on {rke} using SUSE Virtualization and {rancher}.
It will guide you through the steps of:

* Installing SUSE Virtualization
* Installing {rancher}
* Setting up {rke} clusters
* Deploying mandatory components for {eic}

<?pdfpagebreak?>

## Supported and used versions

The support matrix below outlines the versions of the software we will be using in this guide.

| Product | Version |
| --- | --- |
| {slm} | 6.0 |
| {rke} | 1.31      |
| {rancher} | 2.10.1 |
| SUSE Virtualization | 1.4.1 |
| {cm} | {cm_version} |
| {pg} | {pg_version} |
| {redis} | {redis_version} |
| {istio} | {istio_version} |
| {kiali} | {kiali_version} |
| {prometheus} | {prometheus_version} |
| {grafana} | {grafana_version} |

<dl><dt><strong>❗ IMPORTANT</strong></dt><dd>

While other versions of {cm} may be used, they may not have been tested. 
</dd></dl>

<?pdfpagebreak?>

## Prerequisites

* Get subscriptions for:
  * {rancher4SAP} *
  * {sle_ha} **

+++*+++ The {rancher4SAP} subscription includes support for all required components like {slm}, {rancher} and SUSE Virtualization.

+++**+++ Only needed if you want to set up {rancher} in a high availability setup without the  SUSE Virtualization Load Balancer feature.

Additionally,

* check the storage requirements.
* create a or get access to a private container registry.
* get an SAP S-user ID to access software and documentation from SAP.
* read the relevant SAP documentation:
  * [Release Note for SAP Edge Integration Cell](https://me.sap.com/notes/3247839)
  * [Release Note for SAP ELM Bridge](https://me.sap.com/notes/2946788)  
  * [Installation Guide at help.sap.com](https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell)  

<?pdfpagebreak?>

## Landscape Overview

To run {eic} in a production-ready and supported way, you need to set up multiple Kubernetes clusters and their respective nodes.
These include a Kubernetes cluster where {rancher} is installed to set up and manage both production and non-production clusters.
For this {rancher} cluster, we recommend using three Kubernetes nodes and a Load Balancer.

When using SUSE Virtualization, you can provision all virtual machines required for the example landscape.
While the VMs for the {rancher} cluster must be created directly in SUSE Virtualization, the Kubernetes clusters and the related virtual machines can be created through {rancher}.

The {eic} will need to run in a dedicated Kubernetes cluster.
For an HA setup of this cluster, we recommend using three Kubernetes control planes and three Kubernetes worker nodes.

<?pdfpagebreak?>

For a graphical overview of what is needed, take a look at the landscape overview:

![title=Architecture EIC Cluster](SAP-EIC-Harvester-Architecture.svg)

* The grey rectangles represent physical servers (hardware).
* The orange rectangles represent SUSE Virtualization instances.
* The blue rectangles represent Kubernetes clusters.
* The green rectangles represent virtual machines.

This graphic overview is used throughout the guide to illustrate the purpose and context of each step.

**📌 NOTE**\
If you want to test upgrades of SUSE Virtualization, we recommend setting up an additional SUSE Virtualization cluster to isolate the production {eic} instances from the development and test instances.

Starting with installing SUSE Virtualization, we will guide you through the complete setup of a Kubernetes landscape ready for {eic} deployment.

<?pdfpagebreak?>

## SUSE Virtualization

The first step is to set up SUSE Virtualization.
Referring to our overview, this means we will now focus on the orange rectangles displayed in the diagram.

![title=Architecture EIC Cluster SUSE Virtualization](SAP-EIC-Harvester-Architecture-Virtualization.svg)

The advantage of using SUSE Virtualization for {eic} is its ability to easily spin up Kubernetes clusters, 
with virtual machines being automatically deployed. Additionally, there is no need to install {lh}, 
as SUSE Virtualization provides a built-in storage class, offering a convenient way to supply storage to {eic}.

<?pdfpagebreak?>

When you have uploaded the OS image that you want to use, you can set up virtual machines.

In this guide, we describe how to set up three virtual machines to host the {rancher} cluster, which you will use later to create and manage your {eic} clusters.

<a name="instanceLabels"></a>If you plan to use the SUSE Virtualization Load Balancer feature, ensure you add **Instance Labels** to your machines . This is detailed in [SAP-EIC-Harvester-main.adoc#lbconfig](SAP-EIC-Harvester-main.adoc#lbconfig).
For our example, we will use:

|     |     |
| --- | --- |
| Key | Value |
| application | rancher-mgt |

A detailed overview of how to set up the virtual machines can be found at:

<?pdfpagebreak?>

## Installing {rancher} cluster

By now, you should have SUSE Virtualization installed and be able to deploy virtual machines.
Next, we will focus on setting up {rancher}.
Referring to the overview, we will now focus on the first blue rectangles displayed in the diagram.

![title=Architecture EIC Cluster SUSE Rancher Prime](SAP-EIC-Harvester-Architecture-Rancher.svg)

In this guide, we will describe two methods for setting up a load balancer, either using HAProxy [haproxy](#haproxy) or the SUSE Virtualization load balancer feature [Using a SUSE Virtualization Load Balancer](#using-a-suse-virtualization-load-balancer).

#### Using a SUSE Virtualization Load Balancer

##### Configuring the SUSE Virtualization Load Balancer

<?pdfpagebreak?>

## Integrating SUSE Virtualization with {rancher}

<?pdfpagebreak?>

## Installing RKE2 using {rancher}

At this point, SUSE Virtualization and {rancher} should be operational and integrated.
Regarding our overview, we will now focus on the EIC-related cluster, represented by the three blue boxes.

![title=Architecture EIC Cluster](SAP-EIC-Harvester-Architecture.svg)

As soon as the Kubernetes cluster is ready, your next step is to install {pg} and {redis}.

If you already have {pg} and {redis} deployed, you can skip the next chapter and follow the instructions at [Preparing the cluster for {eic}](#preparing-the-cluster-for-{eic}).
If you do not have an instance of {pg} or {redis} available for {eic}, we will guide you through the process of deploying them 
in a Kubernetes cluster in the following chapter.

<?pdfpagebreak?>

## Installing the mandatory databases

In the following chapter, we provide an example for setting up {redis} and {pg}.

**📌 NOTE**\
Keep in mind that the descriptions and instructions provided may differ from the 
deployment requirements for your specific infrastructure and use cases.

### Installing {redis}

Before deploying {redis}, ensure that the requirements described at
https://me.sap.com/notes/3247839 are met.

Also, make sure you understand what grade of persistence you want to achieve for your {redis} cluster.
For more information about persistence in {redis}, see
https://redis.io/docs/management/persistence/.

### Installing {pg}

Before deploying {pg}, ensure that the requirements described at
https://me.sap.com/notes/3247839 are met.

<?pdfpagebreak?>

## Restricted Access for {eic}

This section provides instructions for configuring Restricted Access feature for {eic}.

**📌 NOTE**\
Keep in mind that the descriptions and instructions provided may differ from the 
deployment requirements for your specific infrastructure and use cases.

### Configuring the {istio} Service Mesh

This section guides you through configuring the {istio} Service Mesh for the Restricted Access feature on {eic}.

### Configuring monitoring

This section covers the deployment of key monitoring and observability tools
that integrate with the Istio Service Mesh configured previously in [Configuring the {istio} Service Mesh](#configuring-the-{istio}-service-mesh).

<?pdfpagebreak?>

<?pdfpagebreak?>

## Preparing the cluster for {eic}

If you are using a network without DHCP, you will need to create an IP Pool.
For instructions, refer to the [previous chapter](SAP-EIC-Harvester-main.adoc#ippool).

After this is done, a Kubernetes cluster created as outlined in [the previous chapter](SAP-Rancher-RKE2-Installation.adoc#installRKE2Harvester) 
will automatically be assigned an IP address from the pool for Services of type LoadBalancer.

<?pdfpagebreak?>

## Installing {eic}

At this point, you should be ready to deploy {eic}.
Follow the instructions at https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell
to install {eic} in your prepared environments.

<?pdfpagebreak?>

## Day 2 operations

<?pdfpagebreak?>

## Appendix

<?pdfpagebreak?>

### Using self-signed certificates

In this chapter, we explain how to create self-signed certificates and make them available within Kubernetes. 
We describe two methods: generating them manually on the operating system layer or using `cert-manager` in your downstream cluster.

You should now have the files _server.pem_, _server.key_ and _chained.pem_, which can be used for applications such as Redis or PostgresSQL.

#### Uploading certificates to Kubernetes

#### Using cert-manager

#### Fully removing {rancher}

<?pdfpagebreak?>

## Legal notice

<?pdfpagebreak?>
