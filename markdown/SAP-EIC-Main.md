# SAP {eic} on SUSE

## Introduction

This guide describes how to prepare your infrastructure for the installation of {eic} on {rke} using {rancher}.
It will guide you through the steps of:

* Installing {rancher}
* Setting up {rke} clusters
* Deploying mandatory components for {eic}

<?pdfpagebreak?>

## Supported and used versions

The support matrix below shows which versions of the given software we will use in this guide.

| Product | Version |
| --- | --- |
| {slem} | {slem_version} |
| {rke} | 1.31      |
| {rancher} | {rancher_version} |
| {lh} | {lh_version} |
| {cm} | {cm_version} |
| {metallb} | {metallb_version}  |
| {pg} | {pg_version} |
| {redis} | {redis_version} |
| {istio} | {istio_version} |
| {kiali} | {kiali_version} |
| {prometheus} | {prometheus_version} |
| {grafana} | {grafana_version} |

<dl><dt><strong>❗ IMPORTANT</strong></dt><dd>

Other versions of {metallb} or {cm} can be used, but they may not have been tested. 
</dd></dl>

<?pdfpagebreak?>

## Prerequisites

* Get subscriptions for:
  * {rancher4SAP} *
  * {sle_ha} **

+++*+++ The {rancher4SAP} subscription holds support for all required components like {slem}, {rancher} and {lh}.

+++**+++ Only needed if you want to set up {rancher} in a high availability setup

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

To run {eic} in a production-ready and supported way, you need to set up multiple Kubernetes clusters and their nodes.
Those comprise a Kubernetes cluster, where you will install {rancher} to set up and manage the production and non-production clusters.
For this {rancher} cluster, we recommend using three Kubernetes nodes and a load balancer.

The {eic} will need to run in a dedicated Kubernetes cluster.
For an HA setup of this cluster, we recommend using three Kubernetes control planes and three Kubernetes worker nodes.

For a graphical overview of what is needed, take a look at the landscape overview:

![title=Architecture Overview](SAP-EIC-Architecture.svg)

* The dark blue rectangles represent Kubernetes clusters.
* The olive rectangles represent Kubernetes nodes that hold the roles of Control Plane and Worker combined.
* The green rectangles represent Kubernetes Control Plane nodes.
* The orange rectangles represent Kubernetes Worker nodes.

This graphic overview is used throughout the guide to illustrate the purpose and context of each step.

Starting with installing the operating system of each machine or Kubernetes node, we will guide you through the complete setup of a Kubernetes landscape ready for {eic} deployment.

<?pdfpagebreak?>

## Installing {slem} {slem_version}
There are several ways to install {slem} {slem_version}. For this best practice guide, we use the installation method via graphical installer. 
But in cloud native deployments, it is highly recommended to use Infrastructure-as-Code technologies to fully automate the deployment and lifecycle processes. 

<?pdfpagebreak?>

## Installing {rancher} cluster

By now, you should have the operating system installed on every Kubernetes node.
You are ready to install a {rancher} cluster.
Referring to the landscape overview, we now focus on how to set up the upper section of the graphic below:

![title=Architecture SUSE Rancher Prime](SAP-EIC-Architecture-Rancher.svg)

<?pdfpagebreak?>

## Installing RKE2 using {rancher}

After having installed the {rancher} cluster, you can use it to create {rke} clusters for {eic}.
SAP recommends setting separate QA/Dev systems for {eic} in addition to a production landscape. 
Both can be configured similarly using {rancher}, as described in this chapter.
Referring to the landscape overview, we now focus on the lower section of the graphic below:

![title=Architecture Overview RKE2](SAP-EIC-Architecture-RKE2.svg)

<?pdfpagebreak?>

## Preparing storage

To make storage available for Kubernetes workloads, prepare the storage solution you want to use.
In this chapter, we describe how to set this up and how to prepare it for consumption by {eic}.

The storage solutions tested by SAP and SUSE are presented below, along with links to chapters detailing how to set them up and configure them.

* {lh} [Longhorn](#Longhorn)
* {netapp} {trid} [NetApp](#NetApp)

<?pdfpagebreak?>

<?pdfpagebreak?>

<?pdfpagebreak?>

## Installing {metallb} and databases

In the following chapter, we present an example for setting up {metallb}, {redis} and {pg}.

**📌 NOTE**\
Keep in mind that the descriptions and instructions below might differ from the deployment you need for your specific infrastructure and use cases.

### Logging in to {rac}

To access the {rac}, you need to log in. You can do this using the console and Helm client.
The easiest way to do so is to use the built-in shell in {rancher}. To access it, navigate to your cluster and click **Kubectl Shell** as shown below:

![title=Rancher Shell Access](EIC-Rancher-Kubectl-Button.png)

A shell will open as shown in the image below:

![title=Rancher Shell Overview](EIC-Rancher-Kubectl-Shell.png)

You must log in to {rac}. This can be done as follows:

```bash
helm registry login dp.apps.rancher.io/charts -u <yourUser> -p <your-token>
```

### Installing {metallb} on Kubernetes cluster

The following chapter should guide you through the installation and configuration of {metallb} on your Kubernetes cluster used for {eic}.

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
Keep in mind that the descriptions and instructions provided might differ from the 
deployment requirements for your specific infrastructure and use cases.

### Configuring the {istio} Service Mesh

This section guides you through configuring the {istio} Service Mesh for the Restricted Access feature on {eic}.

### Configuring monitoring

This section covers the deployment of key monitoring and observability tools
that integrate with the Istio Service Mesh configured previously in [Configuring the {istio} Service Mesh](#configuring-the-{istio}-service-mesh).

<?pdfpagebreak?>

<?pdfpagebreak?>

## Installing {eic}

At this point, you should be able to deploy {eic}.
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
