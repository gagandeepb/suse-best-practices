# SAP Data Intelligence 3 on CaaS Platform 4.2: Installation Guide

## Introduction

This guide describes the on-premises installation of SAP Data Intelligence 3 on
SUSE CaaS Platform 4.2.

## Prerequisites

### Hardware

For **sizing** information, see in addition the SAP documentation:
[Sizing Guide for SAP Data Intelligence](https://help.sap.com/viewer/835f1e8d0dde4954ba0f451a9d4b5f10/3.0.latest/en-US)

At least eight nodes are needed for a Kubernetes cluster for production use.

* Minimal requirements:
  * three master nodes
  * four worker nodes
  * one or two loadbalancers (these can be virtual machines)

For the installation of SUSE CaaSP 4.2, additional hosts are needed:

* Management host
* Registry for storing container images

These can be virtual machines.

### Software

* SUSE Linux Enterprise 15 SP1
* SUSE CaaSP 4.2

## Installing SUSE CaaSP 4.2

### Documentation

SUSE CaaS Platform 4.2 is documented here:

* [SUSE CaaS Platform product documentation](https://documentation.suse.com/suse-caasp/4.2/)

### Preparations

On all the nodes, install SUSE Linux Enterprise 15 SP1 or higher, as per the
documentation for CaaS Platform 4.2.

On each respective node, the following modules or products are required.

* Management host:
  * SUSE Linux Enterprise 15 SP1
  * SUSE Linux Enterprise 15 SP1 Containers Modules
  * SUSE Linux Enterprise 15 SP1 Public Cloud
  * SUSE CaaSP 4
* Kubernetes master nodes:
  * SUSE Linux Enterprise 15 SP1
  * SUSE Linux Enterprise 15 SP1 Public Cloud
  * SUSE CaaSP 4
* Kubernetes worker nodes:
  * SUSE Linux Enterprise 15 SP1
  * SUSE Linux Enterprise 15 SP1 Public Cloud
  * SUSE CaaSP 4
* Loadbalancer host:
  * SUSE Linux Enterprise Server for SAP applications 15 SP1 

    or

  * SUSE Linux Enterprise 15 SP1 plus High Availability Extension

### Installing the SUSE CaaSP 4 cluster nodes

* Install SUSE Linux Enterprise 15 SP1.

  **📌 NOTE**\
  Use the "Expert Partitioner" to disable and remove any automatically-configured
  swap partitions on the Kubernetes nodes.

See the relevant product documentation:

* [SUSE Linux Enterprise Server 15 SP1 Deployment Guide](https://documentation.suse.com/sles/15-SP1/single-html/SLES-deployment/#book-sle-deployment)
* [SUSE CaaS Platform Deployment Guide](https://documentation.suse.com/suse-caasp/4.2/)

### Installing the loadbalancer for the Kubernetes cluster

* Install SUSE Linux Enterprise 15 SP1
* Install `ha-proxy` or `nginx`
* Configure the loadbalancer

See the relevant product documentation:

* [SUSE CaaS Platform Deployment Guide](https://documentation.suse.com/suse-caasp/4.2/single-html/caasp-deployment/)

### Installing the management workstation

* Install SUSE Linux Enterprise 15 SP1
* Add the necessary SUSE Linux Enterprise 15 SP1 modules: value

  ```
  $ sudo SUSEConnect -r CAASP_REGISTRATION_CODE
  $ sudo SUSEConnect -p sle-module-containers/15.1/x86_64
  $ sudo SUSEConnect -p caasp/4.0/x86_64 -r CAASP_REGISTRATION_CODE
  $ sudo SUSEConnect -p sle-module-python2/15.1/x86_64
  ```

### Bootstrapping the SUSE CaaSP 4 cluster

* Run the `skuba` tool for initialization of the cluster.
* Make sure that `ssh` is working between all nodes without using passwords, and
configure `ssh-agent`.

  ```
  $ eval `ssh-agent`
  $ ssh-add <path to key>
  ```

  ```
  $ skuba cluster init --control-plane <LB IP/FQDN> my-cluster
  ```
* Bootstrap the cluster:

  ```
  $ cd my-cluster
  $ skuba node bootstrap --target <IP/FQDN> <NODE NAME>
  ```
* Add additional master nodes:

  ```
  $ cd my-cluster
  $ skuba node join --role master  --target <IP/FQDN> <NODE NAME>
  ```
* Repeat this for all the master nodes.
* Add the worker nodes:

  ```
  $ cd my-cluster
  $ skuba node join --role worker --target <IP/FQDN> <NODE NAME>
  ```
* Repeat this for all worker nodes.
* Finally, check the cluster status.

  ```
  $ cd my-cluster
  $ skuba cluster status
  $ cp -av  ~/my-cluster/admin.conf  ~/.kube/config
  $ kubectl get nodes -o wide
  ```

<?pdfpagebreak?>

## Adding secure private Docker Registry for container images

**💡 TIP**\
This step is optional if you already have a private secure Docker Registry.
If you skip this chapter, follow the instructions in [SUSE Enterprise Storage](#suse-enterprise-storage).

To satisfy the requirements for SAP Data Intelligence 3, you also need a Docker
Registry. The easiest way to build and manage one is using the [Harbor project](https://goharbor.io/).

To this end, you need to create a dedicated server for your Docker registry and the
Harbor stack.

**⚠️ WARNING**\
As Docker only allows characters within the range [a-z],[A-Z],[0-9] and
'-' for domain names, make sure that your FQDN does not contain any other
characters.

In our example, the server will be connected to a local bridge which provides
common services (DNS, SMT, Docker-registry) for the SAP Data Intelligence stack.
The FQDN of this server will be `harbor-registry.example.com`.

### Prerequisites

Find the prerequisites for Harbor here: [Harbor Installation Prerequisites](https://goharbor.io/docs/2.1.0/install-config/installation-prereqs/)

Before you can set up Harbor, you need to install Docker and Docker Compose.

* To install Docker, run:

  ```
  # zypper in -y docker
  ```
* To install Docker Compose, you must download the executable from its
[GitHub repository](https://github.com/docker/compose) and save it into a
directory within your $PATH.

  For example, run:

  ```
  # curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

  # chmod +x /usr/local/bin/docker-compose

  # ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
  ```

The next steps will generate the certificates used to make Harbor secure.
These can also be found in the document [Configure HTTPS Access to Harbor](https://goharbor.io/docs/2.1.0/install-config/configure-https/).

1. First, generate a CA certificate private key:

   ```
   # openssl genrsa -out ca.key 4096
   ```
2. Then, generate a certificate with the given key for your domain.

   **📌 NOTE**\
   For all further steps, replace &lt;FQDN> with your fully qualified domain name. 
   In our example, this would be `harbor-registry.example.com`.

   ```
   # openssl req -x509 -new -nodes -sha512 -days 3650 \
     -subj "/C=DE/ST=BW/O=SUSE/CN=<FQDN>" \
     -key ca.key \
     -out ca.crt
   ```

   Your CA certificate is now ready for use.
3. Next, you must generate a server certificate as follows:

   ```
   # openssl genrsa -out <FQDN>.key 4096
   ```
4. Generate a certificate signing request (CSR):

   ```
   # openssl req -sha512 -new \
     -subj "/C=DE/ST=BW/O=SUSE/CN=<FQDN>" \
     -key <FQDN>.key \
     -out <FQDN>.csr
   ```
5. Create an `x509 v3` extension file with the following content:

   ```
   authorityKeyIdentifier=keyid,issuer
   basicConstraints=CA:FALSE
   keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
   extendedKeyUsage = serverAuth
   subjectAltName = @alt_names

   [alt_names]
   DNS.1=<FQDN>
   DNS.2=<hostname>
   ```
6. Use the extension file to generate a certificate:

   ```
   # openssl x509 -req -sha512 -days 3650 \
     -extfile v3.ext \
     -CA ca.crt -CAkey ca.key -CAcreateserial \
     -in $fqdn.csr \
     -out $fqdn.crt
   ```
7. Copy the `.crt` and `.key` files to the system’s certificate directory:

   ```
   # cp <FQDN>.crt /etc/pki/trust/anchors/
   # cp <FQDN>.key /etc/pki/trust/anchors/
   ```
8. As Docker interprets `.crt` files as CA certificates and `.cert` files as
clients, you must convert your `.crt` file as follows:

   ```
   # openssl x509 -inform PEM -in <FQDN>.crt -out $<FQDN>.cert
   ```
9. You can now copy the newly created certificates to your Docker certificate
directory. If the directory `/etc/docker/certs.d` does not exist, create it.

   ```
   # mkdir /etc/docker/certs.d/<FQDN>
   # cp <FQDN>.cert /etc/docker/certs.d/<FQDN>/
   # cp <FQDN>.key /etc/docker/certs.d/<FQDN>/
   # cp ca.crt /etc/docker/certs.d/<FQDN>/
   ```

   **📌 NOTE**\
   If you want to expose your registry on a port other than 443, you must
   create a directory `/etc/docker/certs.d/<FQDN>:<Port>` and copy the certificates to
   this directory instead.
10. To introduce the certificates to Docker, restart the Docker daemon:

   ```
   # systemctl restart docker
   ```

### Setting up Harbor

1. Fetch the Harbor installer and extract its contents:

   ```
   # wget https://github.com/goharbor/harbor/releases/download/v2.1.1/harbor-online-installer-v2.1.1.tgz
   # tar xvf harbor-online-installer-v2.1.1.tgz
   ```
2. Enter the extracted directory:

   ```
   # cd harbor
   ```
3. Within this directory, you should find a file called `harbor.yml.tmpl`. It contains
the configuration for the Harbor Registry and must be adjusted.
   1. First, edit the `hostname` field and enter your FQDN.
   2. Next, update the **HTTPS** configuration. The subentries `certificate` and
   `private_key` must be adjusted so they point to the `.crt` and `.key` files you
   created in [Prerequisites](#prerequisites).

      This should look like the following:

      ![title="Harbor Configuration File"](harbor_yml.png)

      If you want to expose registry on a port other than 443, you can change the `port`
      sub-entry to match your desired port.
   3. You should also change the `administrator` password for Harbor, which by default
   is defined in the field `harbor_admin_password: Harbor12345`.
   4. The last field to mention is `data_volume: /data`, which defines where all
   Harbor data will be stored. If you want Harbor to store the data somewhere else,
   enter the path to the desired directory here.
4. When done, save your changes, and rename the file by removing the `.tmpl`
suffix:

   ```
   # mv harbor.yml.tmpl harbor.yml
   ```
5. As Harbor uses `nginx` as a reverse proxy for all services, you must run the
`prepare` script to configure it correctly:

   ```
   # ./prepare
   ```
6. You can now start the needed containers using Docker Compose:

   ```
   # docker-compose up -d
   ```

   Harbor should now be up and running.
7. Distribute the CA certificate to all Kubernetes nodes, so they can access the
registry. Run the following commands on all the nodes:

   ```
   # scp <FQDN>:/etc/docker/certs.d/<FQDN>/ca.crt /etc/docker/certs.d/<FQDN>/<FQDN>.crt
   # systemctl restart docker
   ```

   For the example &lt;FQDN> of `harbor-registry.example.com`, this looks like the following:

   ```
   # scp harbor-registry.example.com:/etc/docker/certs.d/harbor-registry.example.com/ca.crt /etc/docker/certs.d/harbor-registry.example.com/harbor-registry.example.com.crt
   # systemctl restart docker
   ```

### Verifying configuration and setting up Harbor projects

To verify Harbor is running, you may access its Web front-end by visiting
<span>https://</span>&lt;FQDN> from your browser.

You may get a warning about an insecure certificate, which looks similar to this:

![title="Harbor Certificate Warning"](harbor_security_warning.png)

You can toggle the lower box by clicking `Advanced...`
Then click `Accept the Risk and Continue`. 
You will be redirected to the login page of your Harbor registry.

![title="Harbor Login"](harbor_login.png)

Enter `admin` as the user name and enter the password specified in the `harbor.yml`
file. By default, this is "Harbor12345".

By default, you will be redirected to the project page which holds the
"libraries" project.

![title="Harbor Projects"](harbor_projects.png)

You should also check if the Docker clients on your Kubernetes nodes can
access the registry. To do so, run:

```
# docker login <FQDN>
```

You will be prompted to enter a user name and password. Use `admin` for the
user name, and the password you set in `harbor.yml` (default: "Harbor12345").

If Docker can access the registry, you will see a message displayed that states
"Login Succeeded" or similar.

If your machines cannot resolve the FQDN of your registry, edit your
`/etc/hosts` file and add a line with the following information:

```
<IP>  <FQDN>  <Hostname>
```

In our example, this will look as follows:

```
192.168.180.100  harbor-registry.example.com  harbor-registry
```

Create the namespaces on your registry that are needed for SAP Data Intelligence
3:

* `com.sap.hana.container`
* `com.sap.datahub.linuxx86_64`
* `com.sap.datahub.linuxx86_64.gcc6`
* `consul`
* `elasticsearch`
* `fabric8`
* `google_containers`
* `grafana`
* `kibana`
* `prom`
* `vora`
* `kaniko-project`
* `com.sap.bds.docker`

<?pdfpagebreak?>

## SUSE Enterprise Storage

**💡 TIP**\
This step is optional if you already have a storage that provides RBD
volumes and/or S3 buckets. If you skip this chapter, follow the instructions in [Installing SAP Data Intelligence 3](#installing-sap-data-intelligence-3).

An on-premises installation of SAP Data Intelligence 3 requires SUSE Enterprise
Storage 5.5 or higher.

If you plan to use SUSE Enterprise Storage not only for your Kubernetes dynamic
storage class but also for your Kubernetes control plane (virtualized or
not), you should reserve enough resources to address the `etcd`
requirements specified in the [`etcd` Hardware recommendations](https://etcd.io/docs/current/op-guide/hardware/)

The following steps will deploy a minimalist, virtualized, test-oriented
instance of SUSE Enterprise Storage 6. In our example, we will build a four-nodes (1 Admin + 3 OSD) Ceph
cluster.

### Before starting

* Obtain registration codes for SUSE Linux Enterprise Server 15 SP1 and SUSE
Enterprise Storage from https://scc.suse.com, or have SMT/RMT properly set up
and already mirroring these products.

<?pdfpagebreak?>

* [SCC](https://scc.suse.com)

  ![title="SUSE Customer Center - SUSE Linux Enterprise Server"](scc-sle.png)

<?pdfpagebreak?>

* [SMT](https://documentation.suse.com/smt/11.3/html/SLE-smt/index.html)

  ![title="SUSE Customer Center - SUSE Enterprise Storage](scc-ses.png)

<?pdfpagebreak?>

### Setting up the machines

1. Download the installation media for SUSE Linux Enterprise Server 15 SP1, for example from:

   * SUSE Linux Enterprise Server:
     * https://www.suse.com/download/sles/
   * SUSE Enterprise Storage:
     * https://www.suse.com/download/ses/
2. To install the software, boot the destination machine and insert the installation media.
After boot, you should see a screen like this:

   ![title="SLES Setup Initial Page"](SLES_Setup_Init.png)
3. Select your preferred language and keyboard layout. Then select
the option "SUSE Linux Enterprise Server 15 SP1" and click the "Next" button.
4. You need to agree to the license agreement. Click "Next" again.
5. The registration screen should be displayed.

   ![title="SLES Setup Registration Page"](SLES_Setup_Registration.png)
6. Now, either enter your e-mail and the registration code you collected from the
SCC as described in the previous chapter, or select "Register System via local
SMT Server" and enter the URL of your SMT server.
7. If required, you can use the **Network Configuration** button at the top right to configure your network settings.

   ![title="SLES Setup Add On Product Page"](SLES_Setup_AddOn.png)
8. When the system is registered, you will see the "Add On Product" page. You
can skip it by clicking the "Next" button again.
9. The "Suggested Partitioning" page will be displayed. You may edit the proposed
partitioning if needed. For our example, we accept the proposal and continue
by clicking the "Next" button.

   ![title="SLES Setup Partitioning Page"](SLES_Setup_Partitioning.png)
10. On the "Clock and Time Zone" page, you should select your preferred Region and
Time Zone.

   ![title="SLES Setup Clock and Time Zone Page"](SLES_Setup_TimeZone.png)

   Click "Other Settings" to open the "Change Date and Time" page. Select the
   "Synchronize with NTP-Server" option. Then select an NTP server and
   click the "Accept" button.

   ![title="SLES Setup Change Date and Time Page"](SLES_Setup_NTP.png)

   **❗ IMPORTANT**\
   All machines in the cluster must synchronize with the same NTP Server!

+
. Next, you can create a user with name and password of your choice. When done, confirm and click "Next".
+
image::SLES_Setup_User.png[title="SLES Setup Create User Page", 480,640]

1. Now the "Installation Settings" page is displayed. Disable the firewall. 
To do so, click the "disable" button located behind "Firewall will be enabled".

   ![title="SLES Setup Installation Settings Page"](SLES_Setup_Firewall.png)
2. To finalize the installation, go to "Extension and Module Selection" and
select "SUSE Enterprise Storage 6 x86_64".

   ![title="SLES Setup Extension Page"](SLES_Setup_Extensions.png)

Set up at least four machines the same way.

### Setting up SUSE Enterprise Storage

Check that your machines have the correct host names:

```
# hostname -f
```

This should output the FQDN of the machine. If this is not the case, you can use
the following command to set the name:

```
# hostnamectl --set-hostname <FQDN>
```

For the document at hand, we use the following machine names:

* `admin.example.com`
* `mon1.example.com`
* `mon2.example.com`
* `mon3.example.com`

To ensure that DNS resolution for these names works properly, you should edit
the `/etc/hosts` file on the nodes as follows:

```
127.0.0.1   localhost
<Admin-IP>  admin.example.com admin
<Mon1-IP>   mon1.example.com  mon1
<Mon2-IP>   mon2.example.com  mon2
<Mon3-IP>   mon3.example.com  mon3
```

If you do not know the IP address of a machine, run:

```
$ ip a
```

This should output something similar to the following:

![title="Fetch IP"](fetch_ip.png)

#### Preparing the nodes

1. On the OSD Nodes, install `salt-minion` and `deepsea`:

   ```
   # zypper in -y salt-minion deepsea
   ```
2. On the Admin Node, install `salt-minion`, `salt-master`, and `deepsea`:

   ```
   # zypper in -y salt-minion salt-master deepsea
   ```
3. Set the Salt master on all machines by editing the associated line:

   ```
   # echo "master: admin.example.com" > /etc/salt/minion
   ```
4. On the Admin node, enable the `salt-master` service:

   ```
   # systemctl enable salt-master --now
   ```
5. Enable the `salt-minion` service on all nodes:

   ```
   # systemctl enable salt-minion --now
   ```
6. Now accept the Salt keys on the admin node:

   ```
   # salt-key --accept-all -y
   ```

   **💡 TIP**\
   To check the keys, use the command `salt-key -L`. This should output something like:

   ![title="Salt Keys"](salt-key.png)
7. Make all nodes DeepSea minions:

   ```
   # echo "deepsea_minions: '*'" > /srv/pillar/ceph/deepsea_minions.sls
   ```
8. Synchronize your Salt minions:

   ```
   # salt '*' saltutil.sync_all
   ```
9. Make sure your desired disks are all cleared. To this end, you can use:

   ```
   # wipefs -a /dev/vdb
   ```

   **📌 NOTE**\
   Be aware that you might need to change the device (`vdb`) here. Ensure
   you clear all disks on all nodes.
10. Apply the cleared disks by using:

   ```
   # salt '*' state.apply ceph.subvolume
   ```

#### Deploying the cluster

**💡 TIP**\
You can watch the progress of the Ceph stages in a separate
terminal with the command `deepsea monitor`.

Now you can run the first stage of deploying the Ceph cluster.

1. First, prepare the cluster:

   ```
   # salt-run state.orch ceph.stage.prep
   ```
2. The result for the preparation stage should look similar to this:

   ![title="Cluster Deployment - Preparation"](ceph-stage-0.png)
3. The next stage is collecting information about the nodes:

   ```
   # salt-run state.orch ceph.stage.discovery
   ```

   ![title="Cluster Deployment - Stage 1"](ceph-stage-1.png)
4. Before you can run the last three stages, you must provide a role
configuration for the nodes. This will be stored in  `/srv/pillar/ceph/proposals/policy.cfg`.
This example uses the following configuration:

   ```
   #General config
   config/stack/default/global.yml
   config/stack/default/ceph/cluster.yml

   #CEPH Cluster members
   cluster-ceph/cluster/admin.example.com.sls
   cluster-ceph/cluster/mon1.example.com.sls
   cluster-ceph/cluster/mon2.example.com.sls
   cluster-ceph/cluster/mon3.example.com.sls

   #CEPH Admin nodes
   role-admin/cluster/mon1.example.com.sls
   role-admin/cluster/mon2.example.com.sls
   role-admin/cluster/mon3.example.com.sls

   #CEPH Master node
   role-master/cluster/admin.example.com.sls

   #CEPH Manager nodes
   role-mgr/cluster/mon1.example.com.sls
   role-mgr/cluster/mon2.example.com.sls
   role-mgr/cluster/mon3.example.com.sls

   #CEPH Monitor nodes
   role-mon/cluster/mon1.example.com.sls
   role-mon/cluster/mon2.example.com.sls
   role-mon/cluster/mon3.example.com.sls

   #CEPH RGW nodes
   role-rgw/cluster/admin.example.com.sls
   role-rgw/cluster/mon1.example.com.sls
   role-rgw/cluster/mon2.example.com.sls
   role-rgw/cluster/mon3.example.com.sls

   #CEPH Storage nodes
   role-storage/cluster/admin.example.com.sls
   role-storage/cluster/mon1.example.com.sls
   role-storage/cluster/mon2.example.com.sls
   role-storage/cluster/mon3.example.com.sls
   ```
5. You can now safely deploy your configuration:

   ```
   # salt-run state.orch ceph.stage.configure
   ```

   ![title="Cluster Deployment - Stage 2"](ceph-stage-2.png)
6. Deploy your configuration to the cluster:

   ```
   # salt-run state.orch ceph.stage.deploy
   ```

   ![title="Cluster Deployment - Stage 3"](ceph-stage-3.png)
7. When the deployment stage has been successfully passed, check the cluster
health to insure that all is running properly.

   ```
   # ceph -s
   ```

   ![title="Checking Cluster Health"](ceph-health.png)
8. The last stage to run is deploying the service roles, which were specified
in the `policy.cfg` file:

   ```
   # salt-run state.orch ceph.stage.services
   ```

   ![title="Cluster Deployment - Stage 4"](ceph-stage-4.png)

### Access the dashboard and create a new pool

After the Ceph cluster is up and running, you must create a pool for SAP Data
Intelligence 3.

In our example, we will use the dashboard for this purpose.

1. The dashboard is published by any of the monitor nodes. To access it, use a Web
browser:

   ![title="Cluster Dashboard"](ceph-dashboard-login.png)

   Get the credentials to log in by running the following command on the
   Admin Node:

   ```
   # salt-call grains.get dashboard_creds
   ```

   ![title="Cluster Dashboard Login"](ceph-dashboard-creds.png)

   After logging in, the landing page should appear.
2. Select the "Pools" tab at the top of the page:

   ![title="Cluster Dashboard Landing Page"](ceph-dashboard-landing.png)

   The Pools page gives an overview of the currently defined pools.
3. Click the "Create" button at the top of the table to create a new pool:

   ![title="Cluster Dashboard Pools"](ceph-dashboard-pools.png)
4. Enter the name of the pool. As "Pool type", select `replicated`.
5. On the left side of "Applications", click the pencil symbol and select `rbd`.
6. Confirm the creation of the pool by clicking the "CreatePool" button at the
bottom.

   ![title="Cluster Dashboard Creating Pools"](ceph-dashboard-create-pool.png)

   **❗ IMPORTANT**\
   Make note of the name of the pool. It will be needed in [Creating Storage Class](#creating-storage-class).
7. After this, the pools page is displayed again, and the newly created pool is shown
in the table of pools.

   ![title="Cluster Dashboard New Pool"](ceph-dashboard-pools2.png)
8. Now provide access to this pool through an RBD device. Go to the
RDB overview page by selecting "Block->Images"

   ![title="Cluster Dashboard Accessing Pool"](ceph-dashboard-access-rbd.png)

   An overview of the configured RDBs is displayed.
9. Click the **Create** button.

   ![title="Cluster Dashboard RDB Overview"](ceph-dashboard-rbd.png)
10. Enter the name, and if it is not already selected, select the
previously created pool. Select the size of the RBD and confirm the creation by
clicking the "CreateRBD" button.

   ![title="Cluster Dashboard Creating New RDB"](ceph-dashboard-create-rbd.png)

   The overview page of the RBDs is shown again. It now contains your newly created RBD.

   ![title="Cluster Dashboard RDB Updated Overview"](ceph-dashboard-rbd2.png)

At this point, the SUSE Enterprise Storage cluster is ready for usage with SAP Data Intelligence.

## Installing SAP Data Intelligence 3 on top of SUSE CaaSP 4.2

### Documentation

* SAP Notes:
  * [Release Notes for SAP Data Intelligence 3](https://launchpad.support.sap.com/#/notes/2871970)
  * [Installation Guide for SAP Data Intelligence 3](https://help.sap.com/viewer/a8d90a56d61a49718ebcb5f65014bbe7/3.0.latest/en-US)

### Planning the installation with the SAP Maintenance Planner

For the installation of SAP Data Intelligence, you should start here:
[SAP Maintenance Planner](https://support.sap.com/en/alm/solution-manager/processes-72/maintenance-planner.html)

**📌 NOTE**\
You need to have your SAP `S-User` available.

* The landing page of the SAP Maintenance Planner looks as follows:

  ![title="SAP Maintenance Planner Start page"](SAP-DI-30-CaaSP42-0001.png)

  Click "Plan a New System" on the right.
* The next page displayed looks as follows:

  ![title="SAP Maintenance Planner: Select Plan"](SAP-DI-30-CaaSP42-0002.png)

  You will see a circle where all options except the option "Plan" are greyed out.
  Click the "Plan" option.
* The next page shows the "Define Change" step of your planning:

  ![title="SAP Maintenance Planner: Select Container Based Product"](SAP-DI-30-CaaSP42-0003.png)
* On the left, there is a window with three toggle buttons. Select
"CONTAINER BASED" and click "OK":

  ![title="SAP Maintenance Planner: Select Container Based Product #2"](SAP-DI-30-CaaSP42-0004.png)
* To the right, the option "SAP DATA INTELLIGENCE" should appear. When you select
it, a sub-selection should open with choices for "SAP DATA INTELLIGENCE 3" and
"SAP DATA HUB 2". Select "SAP DATA INTELLIGENCE 3":

  ![title="SAP Maintenance Planner: Select Data Intelligence 3"](SAP-DI-30-CaaSP42-0005.png)
* A pop-up window will appear to inform you about the related SAP note. Click
"Continue" to proceed:

  ![title="SAP Maintenance Planner: Select Continue"](SAP-DI-30-CaaSP42-0006.png)
* On the right hand side, a drop-down box is shown with "Select Support Package
Stack". Click this, and select from the available patch levels as needed:

  ![title="SAP Maintenance Planner: Select from available patch levels as you need. "](SAP-DI-30-CaaSP42-0007.png)
* To the left, the sub-selection for "SAP DATA INTELLIGENCE 3" will need changes.
Select what you need and click the "Confirm Selection" at the very right:

  ![title="SAP Maintenance Planner: Select according your needs and confirm."](SAP-DI-30-CaaSP42-0008.png)
* An overview of your selection is shown. If this fits your needs, click the
"Next" button at the upper right corner:

  ![title="SAP Maintenance Planner: Select next if satisfied"](SAP-DI-30-CaaSP42-0009.png)
* Next, select the operating system upon which SAP Data Intelligence will
be installed. Select "Linux on x86_64 64bit" and click "Confirm Selection":

  ![title="SAP Maintenance Planner: Select Linux and confirm"](SAP-DI-30-CaaSP42-0010.png)
* The next page shows the preselected files to use and download. Again, click
the "Next" button on the upper right:

  ![title="SAP Maintenance Planner: Confirm"](SAP-DI-30-CaaSP42-0011.png)
* You should now arrive at the "Download Files" page. The required **SLC bridge**
is already preselected. Click "Next" to proceed:

  ![title="SAP Maintenance Planner: Execute Plan"](SAP-DI-30-CaaSP42-0012.png)
* Your maintenance plan is shown as PDF. Confirm everything by clicking the
"Execute Plan" button on the upper right side:

  ![title="SAP Maintenance Planner: Download Stack.xml and SLC Bridge Installer"](SAP-DI-30-CaaSP42-0013.png)
* Download the **SLC Bridge Installer** and copy it to your management workstation.
You will need this file in [Installing the SAP SLC Bridge](#installing-the-sap-slc-bridge).
* You will be prompted to enter the FQDN and the port of the machine your SLC
bridge will run on:

  ![title="SAP Maintenance Planner: Enter FQDN of host where the SLC Bridge will run"](SAP-DI-30-CaaSP42-0014.png)
* Fill in the values. An example looks as follows:

  ![title="SAP Maintenance Planner: Example for host and port"](SAP-DI-30-CaaSP42-0015.png)

### Installing the SAP SLC Bridge

* Download the file containing the SLC Bridge Installer.
* If you have not already done so, copy this file to the management workstation.

* Run the **SLC Bridge Installer** on the management workstation.

  ```
  $ ./SLCB01_<YOUR DOWNLOADED VERSION>.EXE init
  ```

  ![title="SAP SLC Bridge Installer"](SAP-DI-30-CaaSP42-0017.png)
* This interactive script gathers all the necessary information to run the SAP SLC
Bridge, and at the end, deploys it into the CaaSP cluster.

  ![title="SAP SLC Bridge Information"](SAP-DI-30-CaaSP42-0025.png)
* Identify the service port for the SLC Bridge:

  ```
  # kubectl -n sap-slcbridge get pods
  NAME                              READY   STATUS    RESTARTS   AGE
  di-platform-full-product-bridge   2/2     Running   0          3d23h
  slcbridgebase-858f895bd6-74gps    2/2     Running   1          10d
  # kubectl -n sap-slcbridge get svc
  NAME                                      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
  di-platform-full-product-bridge-service   ClusterIP   10.101.2.224   <none>        9000/TCP         3d23h
  slcbridgebase-service                     NodePort    10.97.79.26    <none>        9000:30778/TCP   10d
  ```

  In our example, the port number on which the SLC Bridge listens is `30778`.
* Make a note of this information. It is needed for the installation process via
SAP Maintenance Planner.

  ![title="SAP SLC Bridge"](SAP-DI-30-CaaSP42-0026.png)

### Installing SAP Data Intelligence 3

This section describes the installation of SAP Data Intelligence 3 on top of
SUSE CaaSP 4.2.

#### Preparations

Before the installation of SAP DI 3 can start, some preparation work must be
done:

* Create a namespace on the Kubernetes cluster.
* Define a (default) storage class on the Kubernetes cluster.
* Adapt `PodSecurityPolicies`.
* Create the necessary `ClusterRoleBindings`.
* If you use self-signed certificates for the private registry, a special secret
must be created.

**📌 NOTE**\
Unless otherwise specified, all these tasks are run from the management
workstation.

##### Creating namespace for SAP Data Intelligence 3 on Kubernetes

Define the namespace into which SAP Data Intelligence 3 will be installed:

```
$ kubectl create namespace <YOUR NAMESPACE>
```

##### Creating Storage Class

* Create the storage class to provide volumes for SAP Data Intelligence 3 on
SUSE Enterprise Storage.
* Make sure that you have:
  * the connection data for your SUSE Enterprise Storage at hand
  * the IP addresses and port number (default: 6789) of the monitor nodes of your
  SES cluster
  * created a data pool on your SES cluster for use with SAP Data
  Intelligence 3
  * the name of this pool (`datahub` in this example) available
* Edit the example below to fit your environment.

  ```
  $ cat > storageClass.yaml <<EOF
  apiVersion: storage.kubernetes.io/v1
  kind: StorageClass
  metadata:
    annotations:
      storageclass.kubernetes.io/is-default-class: "true"
    name: datahub
    namespace: default
  parameters:
    adminId: admin
    adminSecretName: ceph-admin-secret
    adminSecretNamespace:  default
    imageFeatures: layering
    imageFormat: "2"
    monitors: <IP ADDRESS OF MONITOR 1>:6789, <IP ADDRESS OF MONITOR 2>:6789, <IP ADDRESS OF MONITOR 3 >:6789
    pool: datahub
    userId: admin
    userSecretName: ceph-user-secret
  provisioner: kubernetes.io/rbd
  reclaimPolicy: Delete
  volumeBindingMode: Immediate
  EOF

  $ kubectl create -f storageClass.yaml
  ```
* Create secrets for the StorageClass.
  * Create the secrets needed to access the storage.
  * Obtain the keys from your SES cluster. These are located in
  `ceph.admin.keyring` and `ceph.user.keyring`.

    You must encode the keys with `base64`.

    ```
    $ echo <YOUR KEY HERE> | base64
    ```

    ```
    $ cat > ceph-admin-secret.yaml <<EOF
    apiVersion: v1
    kind: Secret
    metadata:
        name: ceph-admin-secret
    type: "kubernetes.io/rbd"
    data:
       key: <YOUR BASE64 ENCODED KEY HERE>
    EOF
    ```

    ```
    $ cat > ceph-user-secret.yaml <<EOF
    apiVersion: v1
    kind: Secret
    metadata:
        name: ceph-user-secret
    type: "kubernetes.io/rbd"
    data:
       key: <YOUR BASE64 ENCODED KEY HERE>
    EOF

    $ kubectl apply -f ceph-admin-secret.yaml
    $ kubectl apply -f ceph-user-secret.yaml
    ```
  * Create the credentials for accessing the StorageClass from the namespace where DI 3 will be installed into.

    ```
    $ kubectl -n <YOUR NAMESPACE FOR DI 3> create -f ceph-admin-secret.yaml
    $ kubectl -n <YOUR NAMESPACE FOR DI 3> create -f ceph-user-secret.yaml
    ```

##### Creating `PodSecurityPolicies` and `ClusterRoleBindings`

* PodSecurityPolicies

  ```
  $ kubectl edit psp suse.caasp.psp.privileged
  ```

  Change the `pathPrefix` in `allowedHostPaths` to `/`
* ClusterRoleBindings

  ```
  $ cat > clusterrolebinding.yaml << EOF
  apiVersion: rbac.authorization.k8s.io/v1
  kind: ClusterRoleBinding
  metadata:
    name: suse:caasp:psp:privileged:default
  roleRef:
    apiGroup: rbac.authorization.k8s.io
    kind: ClusterRole
    name: suse:caasp:psp:privileged
  subjects:
  - kind: ServiceAccount
    name: default
    namespace: XXX
  - kind: ServiceAccount
    name: vora-vsystem-XXX
    namespace: XXX
  - kind: ServiceAccount
    name: vora-vsystem-XXX-vrep
    namespace: XXX
  - kind: ServiceAccount
    name: XXX-elasticsearch
    namespace: XXX
  - kind: ServiceAccount
    name: XXX-fluentd
    namespace: XXX
  - kind: ServiceAccount
    name: XXX-nodeexporter
    namespace: XXX
  - kind: ServiceAccount
    name: vora-vflow-server
    namespace: XXX
  - kind: ServiceAccount
    name: mlf-deployment-api
    namespace: XXX
  EOF
  $ sed -i s/XXX/<your-di-namespace>/g clusterrolebinding.yaml
  $ kubectl apply -f clusterrolebinding.yaml
  ```
* Additional changes

  ```
  $ kubectl edit clusterrolebinding system:node
  ```

  Insert the following at the end of the file:

  ```
  subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: Group
    name: system:nodes
  ```
* If you use self-signed SSL certificates for the secure private registry,
create a secret for accessing this registry.

  **📌 NOTE**\
  The certificate chain should be saved in `pem` format into a single file
  called `cert`.

  ```
  export NAMESPACE=<your namespace>
  mv cert cert_with_carriage_return
  tr -d '\r' < cert_with_carriage_return > cert
  kubectl create secret generic cmcertificates --from-file=cert -n $NAMESPACE
  ```

#### Installing SAP Data Intelligence 3

After you successfully finished the preparation stages, proceed with the
installation of SAP Data Intelligence 3. To do so, several steps must be executed.

##### Connecting to the SLC Bridge

* Point your browser to the SLC Bridge service:
  * <span>https://</span>&lt;yournode>:&lt;yourport>/docs/index.html
* Fill in your credentials you created during the deployment of the SLC Bridge.

##### Installing the workflow

* Connect and authenticate to the SLC Bridge service created above. Use the credentials created during the setup of the SLC Bridge:

  ![title="Connect and authenticate to the SLCB Service"](SAP-DI-30-CaaSP42-0030.png)
* Select "Planned software Changes":

  ![title="Installing planned software changes"](SAP-DI-30-CaaSP42-0031.png)
* Select the SAP Data Intelligence deployment required by your needs. Click "Next":

  ![title="Installing the required SAP DI deployment"](SAP-DI-30-CaaSP42-0032.png)
* Enter the Kubernetes namespace created beforehand, for example `di310`. Click "Next":

  ![title="Installing Pre-requisites Check"](SAP-DI-30-CaaSP42-0033.png)

  ![title="Installation Enter kubernetes namespace "](SAP-DI-30-CaaSP42-0034.png)
* Select "Advanced Installation":

  ![title="Installing advanced installation"](SAP-DI-30-CaaSP42-0035.png)
* Enter the URI of your Private secure registry. Click "Next":

  ![title="Installing Private Container registry"](SAP-DI-30-CaaSP42-0036.png)
* Enter a password for the system tenant in SAP DI 3.0:

  ![title="Enter System tenant password"](SAP-DI-30-CaaSP42-0037.png)
* Assign a name to the initially created tenant, for example "default":

  ![title="Assign a name to created default tenant"](SAP-DI-30-CaaSP42-0038.png)
* Create the administrator user for the default tenant in SAP DI 3.0:

  ![title="Create Admin user name of default tenant"](SAP-DI-30-CaaSP42-0039.png)
* Set the password for the administrator user of the default tenant:

  ![title="Set admin user password"](SAP-DI-30-CaaSP42-0040.png)
* If you need a proxy to connect to the Internet, set the proxy settings accordingly:

  ![title="Set proxy settings"](SAP-DI-30-CaaSP42-0041.png)
* Select if you want to use a checkpoint storage:

  ![title="Configure checkpoint storage"](SAP-DI-30-CaaSP42-0042.png)
* Define the storage class that should be used by SAP DI 3.0. Enter the name of
the storage class you created previously:

  ![title="Define storage class to be used"](SAP-DI-30-CaaSP42-0043.png)
* For the SAP DI 3 installation on SUSE CaaSP 4.2 the docker log path needs to be adapted. Check the check box and click "Next":

  ![title="Adapt Docker log path"](SAP-DI-30-CaaSP42-0044.png)
* Enter the docker log path: "/var/log/containers"

  ![title="Enter Docker log path"](SAP-DI-30-CaaSP42-0045.png)
* Enable Kaniko:

  ![title="Enable Kaniko"](SAP-DI-30-CaaSP42-0046.png)
* Here, a different private registry can be configured if needed.
To proceed, click "Next":

  ![title="Configure Docker registry for SAP DI Modeler images"](SAP-DI-30-CaaSP42-0047.png)
* Enable the loading of NFS kernel modules. This ensures that the NFS kernel
modules are loaded on all Kubernetes nodes. Check the check box and click "Next":

  ![title="Loading NFS kernel modules"](SAP-DI-30-CaaSP42-0048.png)
* If needed, enable Network policies. Click "Next":

  ![title="Enable Network policies"](SAP-DI-30-CaaSP42-0049.png)
* Configure timeout during installation, leave the default and click "Next":

  ![title="Configuring timeout during installation of SAP DI 3"](SAP-DI-30-CaaSP42-0050.png)
* In the field "Additional Installation Parameters", enter:

  `-e diagnostic.fluentd.logDriverFormat=regexp -e vsystem.vRep.exportsMask=true`

  ![title="Additional Installation Parameters 1"](SAP-DI-30-CaaSP42-0051.png)

  ![title="Additional Installation Parameters 2"](SAP-DI-30-CaaSP42-0053.png)

* Check the Summary page. Check if the settings are correct:

  ![title="Summary of Installation parameters"](SAP-DI-30-CaaSP42-0054.png)
* Click "Next" to start the deployment of SAP DI 3.0.

Your installation should now be finished.

<?pdfpagebreak?>

## Legal notice

<?pdfpagebreak?>
