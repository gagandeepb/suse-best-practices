* **IMPORTANT**\
SUSE does **not** offer database support for PostgreSQL on Kubernetes.
Find information about support options at [The PostgreSQL Global Development Group](https://www.postgresql.org/support/).
* **IMPORTANT**\
The instructions below describe only one variant of installing PostgreSQL.
There are other possible ways to set up PostgreSQL which are not covered in this guide. 
It is also possible to install PostgreSQL as a single instance on the operating system.
We will focus on installing PostgreSQL in a Kubernetes cluster, as we also need a Redis database, and we will clustering that together.

## Deploying PostgreSQL
Even though PostgreSQL is available for deployment using the {rancher} Apps, we recommend to use the {rac}.
The PostgreSQL chart can be found at https://apps.rancher.io/applications/postgresql.

## Creating secret for {rac}
First, create a namespace and the **imagePullSecret** for installing the PostgreSQL database onto the cluster.
```bash
kubectl create namespace postgresql
```

<a name="pgIPS"></a>How to create the **imagePullSecret** is described in [imagePullSecret](#imagePullSecret).

### Creating secret with certificates
Second, create the Kubernetes secret with the certificates. Find an example how to do this in [selfSignedCertificates](#selfSignedCertificates).

### Installing the application
<a name="pgLIR"></a>Before you can install the application, you need to log in to the registry. Find the instructions in [LoginApplicationCollection](#LoginApplicationCollection).

Create a file **values.yaml** which holds some configurations for the PostgreSQL Helm chart.
The configuration might look like:

```yaml
global:
  # -- Global override for container image registry pull secrets
  imagePullSecrets: ["application-collection"]
images:
  postgresql:
    # -- Image registry to use for the PostgreSQL container
    registry: dp.apps.rancher.io
    # -- Image repository to use for the PostgreSQL container
    repository: containers/postgresql
    # -- Image tag to use for the PostgreSQL container
    tag: "15.7"
auth:
  # -- PostgreSQL username for the superuser
  postgresUsername: postgres
  # -- PostgreSQL password for the superuser
  postgresPassword: "<your_password>"
  # -- Replication username
  replicationUsername: replication
  # -- Replication password
  replicationPassword: "<your_password>"
tls:
  # -- Enable SSL/TLS
  enabled: false
  # -- Name of the secret containing the PostgreSQL certificates
  existingSecret: "postgresqlcert"
  # -- Whether or with what priority a secure SSL TCP/IP connection will be negotiated with the server. Valid values: prefer (default), disable, allow, require, verify-ca, verify-full
  sslMode: "verify-full"
  # -- Certificate filename in the secret (will be ignored if empty)
  certFilename: "server.pem"
  # -- Certificate key filename in the secret (will be ignored if empty)
  keyFilename: "server.key"
  # -- CA certificate filename in the secret (will be ignored if empty)
  caCertFilename: "root.pem"
statefulset:
  # -- Enable the StatefulSet template for PostgreSQL standalone mode
  enabled: true
  # -- Lifecycle of the persistent volume claims created from PostgreSQL volumeClaimTemplates
  persistentVolumeClaimRetentionPolicy:
    ## -- Volume behavior when the StatefulSet is deleted
    whenDeleted: Delete
podSecurityContext:
  # -- Enable pod security context
  enabled: true
  # -- Group ID for the pod
  fsGroup: 1000
```

To install the application, run:
```bash
helm install postgresql oci://dp.apps.rancher.io/charts/postgresql -f values.yaml --namespace=postgresql --version {pg_chart_version}
```
