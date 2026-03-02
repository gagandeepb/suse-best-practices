# SAP Data Intelligence 3 on Rancher Kubernetes Engine 2 using VMware vSAN and vSphere

## Introduction

This guide describes the on-premises installation of SAP Data Intelligence 3.3 on top of VMware vSphere/vSAN cluster and Rancher Kubernetes Engine (RKE) 2. 
This guide does not provide information on how to set up a VMware vsphere / vsan cluster.

In a nutshell, the installation of SAP Data Intelligence 3.3 consists of the following steps:

* Installing VMware virtual machines in the vsphere cluster as dedicated nodes for the RKE 2 cluster
* Creating the configuration of the vsphere CPI/CSI drivers for the use with RKE 2
* Installing RKE 2 Kubernetes cluster on the dedicated nodes
* Deploying SAP Data Intelligence 3.3 on RKE 2 Kubernetes cluster
* Performing post-installation steps for SAP Data Intelligence 3.3
* Testing the installation of SAP Data Intelligence 3.3

To have a fully supported setup, there are two Kubernetes clusters required.
One runs SUSE Rancher Management server and the other runs the actual workload, which for the purpose of this guide is SAP Data Intelligence.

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

<?pdfpagebreak?>

## Legal notice

<?pdfpagebreak?>
