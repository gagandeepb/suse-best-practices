# SAP Data Intelligence 3 on SUSE's Kubernetes Stack

## Introduction

This guide describes the on-premises installation of SAP Data Intelligence 3.3 using Harvester and Rancher Kubernetes Engine (RKE) 2.
In a nutshell, the installation of SAP Data Intelligence 3.3 consists of the following steps:

* Installing Harvester
* Installing Rancher Prime
* Installing RKE 2 Kubernetes cluster on the dedicated nodes
* Deploying SAP Data Intelligence 3.3 on RKE 2 Kubernetes cluster
* Performing post-installation steps for SAP Data Intelligence 3.3
* Testing the installation of SAP Data Intelligence 3.3

To have a fully supported setup, there are two Kubernetes clusters required.
One runs Rancher Prime Management server and the other runs the actual workload, which for the purpose of this guide is SAP Data Intelligence.

## Preparations

* Get a SUSE Linux Enterprise Server 15 SP4 subscription.
* Download the installer for SUSE Linux Enterprise Server 15 SP4.
* Check the storage requirements.
* Create a or get access to a private container registry.
* Get an SAP S-user to access software and documentation by SAP.
* Read the relevant SAP documentation:
  * [Release Note for SAP DI 3](https://launchpad.support.sap.com/#/notes/2871970)
  * [Release Note for SAP SLC Bridge](https://launchpad.support.sap.com/#/notes/2589449)  
  * [Installation Guide at help.sap.com](https://help.sap.com/viewer/a8d90a56d61a49718ebcb5f65014bbe7/3.2.latest/en-US)  

**❗ IMPORTANT**\
Make sure that the Harvester version fits the Rancher Prime version.
A support matrix can be found here:
https://docs.harvesterhci.io/v1.0/rancher/rancher-integration#rancher--harvester-support-matrix

## Installing Rancher Prime

Within the scope of this guide it is recommended to deploy three master nodes (roles: etcd & Control Plane) and four worker nodes (roles: Worker) for SAP Data Intelligence.
Check [Hardware Sizing](#Hardware Sizing) to fill out the machine specific configurations to meet the requirements for the given purpose and [Provisioning virtual machines with RKE2](#Provisioning virtual machines with RKE2) to get an overview how to roll out an RKE2 cluster using Harvester.

When all machines are provisioned and the RKE2 cluster is up and running, a storage must be made available for SAP Data Intelligence.
SUSE offers Longhorn which is a validated storage for SAP Data Intelligence workloads. The next chapter describes how to set up Longhorn.

**❗ IMPORTANT**\
SAP Data Intelligence requires an S3 compatible storage for its backups, which is not delivered by Longhorn. Check 
[the related SAP Note](https://launchpad.support.sap.com/#/notes/2871970) to get an overview of the supported storage solutions together with RKE2.

<?pdfpagebreak?>

## Appendix

<?pdfpagebreak?>

## Legal notice

<?pdfpagebreak?>
