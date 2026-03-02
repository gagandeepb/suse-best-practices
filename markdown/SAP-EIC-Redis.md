* **IMPORTANT**\
SUSE does not offer database support for Redis.
For support requests, contact [Redis Ltd.](https://redis.com/).
* **IMPORTANT**\
The following instructions describe only one variant of installing Redis which is called Redis Cluster.
There are other possible ways to set up Redis that are not covered in this guide.
Check if you require [Redis Sentinel](https://redis.io/docs/management/sentinel/)
instead of [Redis Cluster](https://redis.io/docs/management/scaling/).

## Deploying Redis

Although Redis is available for deployment using the {rancher} Apps, we recommend using the {rac}.
The Redis chart can be found at https://apps.rancher.io/applications/redis.

### Deploying the chart

To deploy the chart, create the related namespace and **imagePullSecret** first.
To create the namespace, run:

```bash
kubectl create namespace redis
```

<a name="redisIPS"></a>Instructions how to create the **imagePullSecret** can be found in [imagePullSecret](#imagePullSecret).

If you want to use self-signed certificates, you can find instructions how to create such in [selfSignedCertificates](#selfSignedCertificates).

<a name="redisLIR"></a>Before you can install the application, you need to log in to the registry. You can find the instructions in [LoginApplicationCollection](#LoginApplicationCollection).

Create a file _values.yaml_ to store some configurations for the Redis Helm chart.
The configuration might look like the following:

```yaml
images:
  redis:
    # -- Image registry to use for the Redis container
    registry: dp.apps.rancher.io
    # -- Image repository to use for the Redis container
    repository: containers/redis
    # -- Image tag to use for the Redis container
    tag: 7.2.5
storageClassName: "longhorn"
global:
  imagePullSecrets: ["application-collection"]
architecture: cluster
nodeCount: 3
auth:
  password: <redisPW>
tls:
  # -- Enable TLS
  enabled: true
  # -- Whether to require Redis clients to authenticate with a valid certificate (authenticated against the trusted root CA certificate)
  authClients: false
  # -- Name of the secret containing the Redis certificates
  existingSecret: "redisCert"
  # -- Certificate filename in the secret
  certFilename: "server.pem"
  # -- Certificate key filename in the secret
  keyFilename: "server.key"
  #  CA certificate filename in the secret - needs to hold the CA.crt and the server.pem
  caCertFilename: "root.pem"
```

To install the application, run:
```bash
helm install redis oci://dp.apps.rancher.io/charts/redis \
-f values.yaml \
--namespace=redis \
--version {redis_chart_version}
```
