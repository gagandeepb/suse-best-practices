## Installing SUSE Private Registry

### Prerequisites

Ensure you meet the requirements for your desired setup:

* [non-HA setups](https://documentation.suse.com/en-us/cloudnative/suse-private-registry/html/private-registry/pr-deployment.html#pr-deployment-prerequisites)
* [HA setups](https://documentation.suse.com/en-us/cloudnative/suse-private-registry/html/private-registry/pr-deployment-ha.html#pr-deployment-ha-prerequisites)

## Deployment

```yaml
expose:
  type: nodePort
  nodePort:
    annotations: {}
    labels: {}
    name: harbor
    ports:
      http:
        nodePort: 30002
        port: 80
      https:
        nodePort: 30003
        port: 443
  tls:
    auto:
      commonName: lu0411v9
externalURL: https://lu0411v9
harborAdminPassword: Harbor12345
imagePullPolicy: IfNotPresent
imagePullSecrets:
- name: suse-registry
```
