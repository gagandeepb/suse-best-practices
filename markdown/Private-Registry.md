# SUSE Private Registry Powered by Harbor 2.1

## Introduction

Cloud Native Application Development and Delivery methods require a registry and a CI/CD (Continuous Integration/Delivery) instance for the development and production of container images.
In many cases, using a public container registry and CI/CD does not allow for enough control. A [private registry](https://kubernetes.io/docs/concepts/containers/images/#using-a-private-registry) can provide that level of control.

SUSE Private Registry Powered by Harbor 2.1 is a fully OCI-compliant container-image registry solution that gives the development team a place to manage, deploy and sign container images (using [Notary](https://docs.docker.com/notary/getting_started/)), fully control access to OCI container images and helm charts via RBAC (role-based access control), and do vulnerability scanning with [Trivy](https://github.com/aquasecurity/trivy).
It is based on [Harbor](https://goharbor.io/docs/2.1.0/) on top of SUSE Linux Enterprise Server.

See [supported-features](#supported-features) for a complete list of supported features.

## Appendix

### Authors

* Boris Bobrov, System Engineer, SUSE
* Christian Almeida de Oliveira, System Engineer, SUSE
* Dirk Müller, Distinguished Engineer, SUSE
* Markus Napp, Senior Technical Writer SUSE CaaS Platform, SUSE
* Stefan Nica, System Engineer, SUSE
* Flávio Ramalho, System Engineer, SUSE
* Robert Simai, Engineering Manager, SUSE
* Jiří Suchomel, SUSE OpenStack Cloud Engineer, SUSE

<?pdfpagebreak?>

## Legal Notice

<?pdfpagebreak?>
