# tag::application-collection[]
# Creating an imagePullSecret for the {rac}

To make the resources available for deployment, you need to create an **imagePullSecret**.
In this guide, we use the name _application-collection_ for it.

**📌 NOTE**\
For details on authenticating with the {rac}, refer to the [{rac}](https://docs.apps.rancher.io/get-started/first-steps/#distribution-platform).

# end::application-collection[]

# tag::create-kubectl[]

## Creating an imagePullSecret using kubectl

Using `kubectl` to create the imagePullSecret is quite easy.
Get your user name and your access token for the {rac}.
Then run:

```bash
kubectl -n <namespace> create secret docker-registry application-collection --docker-server=dp.apps.rancher.io --docker-username=<yourUser> --docker-password=<yourPassword>
```

As secrets are namespace-sensitive, you need to create this for every required namespace.

# end::create-kubectl[]

# tag::eic-links[]

The related secret can then be used for the components:

* [Cert-Manager](SAPDI3-Rancher.adoc#rancherIPS)
* [MetalLB](SAP-EIC-Metallb.adoc#metalIPS)
* [Redis](SAP-EIC-Redis.adoc#redisIPS)
* [PostgreSQL](SAP-EIC-PostgreSQL.adoc#pgIPS)
* Istio ([istioIPS](#istioIPS))
* Kiali ([kialiIPS](#kialiIPS))
* Prometheus ([prometheusIPS](#prometheusIPS))
* Grafana ([grafanaIPS](#grafanaIPS))
* {eic} with Restricted Cluster option ([elmIPS](#elmIPS))

# end::eic-links[]

# tag::eic-harvester-links[]

The related secret can then be used for the components:

* Cert-Manager ([rancherIPS](#rancherIPS))
* Redis ([redisIPS](#redisIPS))
* PostgreSQL ([pgIPS](#pgIPS))
* Istio ([istioIPS](#istioIPS))
* Kiali ([kialiIPS](#kialiIPS))
* Prometheus ([prometheusIPS](#prometheusIPS))
* Grafana ([grafanaIPS](#grafanaIPS))
* {eic} with Restricted Cluster option ([elmIPS](#elmIPS))

# end::eic-harvester-links[]

<?pdfpagebreak?>

# tag::create-rancher[]

## Creating an imagePullSecret using {rancher}

You can also create an imagePullSecret using {rancher}.
To do so, open {rancher} and enter your cluster.

Navigate to **Storage** -> **Secrets** as shown below:

![title=Secrets Menu](EIC-Secrets-Menu.png)

<?pdfpagebreak?>

Click the **Create** button in the top right corner.

![title=Secrets Overview](EIC-Secrets-Overview.png)

A window will appear asking you to select the secret type. Select **Registry** as shown here:

![title=Secrets Type Selection](EIC-Secrets-Types.png)

Enter a name such as _application-collection_ for the secret. In the text box **Registry Domain Name**, enter _dp.apps.rancher.io_.
Enter your user name and password and click the **Create** button at the bottom right.

![title=Secrets Creation Step](EIC-Secret-Create.png)

# end::create-rancher[]
