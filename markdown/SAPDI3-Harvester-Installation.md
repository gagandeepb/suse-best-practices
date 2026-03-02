## Installing SUSE Rancher Harvester

### Introduction

Harvester is the open source Hyper Converged Infrastructure (HCI) solution running on Kubernetes, {lh} and Kubevirt.
Harvester provides the ability to provision, manage and run virtual machines. 

### Prerequisites

Depending on the purpose of the Harvester installation (development, testing or productive use), one or more (virtual) machines are needed.
At the time of writing, the system architecture is x86_64 only.
For the Harvester deployment, the following information should be handy:

* IP addresses for the hosts running Harvester
* IP address to be used as management address
* Gateway address
* IP address of name server
* Access to a time server
* Access to the Internet (for air-gapped installations see: https://docs.harvesterhci.io/v1.1/airgap)

For more information, see the product documentation for Harvester:
https://docs.harvesterhci.io/v1.1/

### Preparing the installation

Before the installation of Harvester can be started, the following steps should be performed:

* Download installation media as needed https://github.com/harvester/harvester/releases
* Prepare hardware to run the Harvester installation on, for example, mount the ISO file.
* Network setup (IP addresses, VLAN)

### Installing Harvester

The installation of Harvester is straight forward:

* Boot the machines dedicated to the Harvester cluster from the installation media.
* After booting the machine, a guided setup leads you through the installation.

![title=Choose Installation Mode](002-Harvester-Install-1.png)

* Provide the following information:
  * Device where the installation is targeted to

![title=Installation target](003-Harvester-Installation-2.png)

* Host name
* IP address 
* Network interface to be used 
* Gateway 

![title=Network configuration](004-Harvester-Installation-3.png)

* DNS servers

![title=DNS configuration](005-Harvester-Installation-4.png)

* Management IP address

![title=Configure Management IP address](006-Harvester-Installation-5.png)

* Define cluster token. This is needed when joining other Harvester nodes.

![title=Define clustertoken](007-Harvester-Installation-6.png)

* Set the node shell access password. Default user is "rancher".

![title=Set password for node access](008-Harvester-Installation-7.png)

* Configure the time server.

![title=Timehost configuration](009-Harvester-Installation-8.png)

* Proxy servers (optional) are being entered.

Finally, a review panel is displayed. 

![title=Review installation settings](010-Harvester-Installation-9.png)

Confirm the configuration. The installation will start.

When the installation is finished, you will see the following screen:

![title=Installation finished](012-Harvester-Installation-11.png)

This means that Harvester is up and running. Be patient as it can take some minutes.

For more installation options, see the Harvester documentation at https://docs.harvesterhci.io/v1.1

For productive environments, it is recommended to set up a Harvester cluster consisting of at least three nodes (or a higher odd number).
To join nodes to the existing Harvester installation, simply select "Join existing Harvester cluster" after booting the node from the installation media.

![title=Join Harvester cluster](029-Harvester-Installation-28.png)

For the installation workflow described, the following information is needed in addition:

* the management VIP
* the cluster token

![title=Harvester VIP](030-Harvester-Installation-29.png)

![title=Cluster token](031-Harvester-Installation-30.png)

### Accessing the management UI

The Harvester HCI is managed via a Web UI:

* Use the management (VIP) address to access the Harvester UI via an Internet browser. Next, set up the administrative account for Harvester.

![title=First Welcome](013-Harvester-Installation-12.png)

* After logging in, the Harvester Cluster overview dashboard is displayed.

![title=Harvester dashboard](014-Harvester-Installation-13.png)
