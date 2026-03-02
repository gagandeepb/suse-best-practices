tag::general-login[]

# Logging in to the Application Collection Registry

To install the Helm charts from the _application-collection_, you need to log in in to the registry. 
This needs to be done with the Helm client. 

To log in to the {rac}, run:
```bash
helm registry login dp.apps.rancher.io/charts -u <yourUser> -p <your-token>
```

end::general-login[]

# tag::eic-reference[]

The login process is needed for the following application installations:

* Cert-Manager ([rancherLIR](#rancherLIR))
* MetalLB ([metalLIR](#metalLIR))
* Redis ([redisLIR](#redisLIR))
* PostgreSQL ([pgLIR](#pgLIR))
* Istio ([istioLIR](#istioLIR))
* Kiali ([kialiLIR](#kialiLIR))
* Prometheus ([prometheusLIR](#prometheusLIR))
* Grafana ([grafanaLIR](#grafanaLIR))

# end::eic-reference[]

# tag::eic-harvester-reference[]

The login process is needed for the following application installations:

* Cert-Manager ([rancherLIR](#rancherLIR))
* Redis ([redisLIR](#redisLIR))
* PostgreSQL ([pgLIR](#pgLIR))
* Istio ([istioLIR](#istioLIR))
* Kiali ([kialiLIR](#kialiLIR))
* Prometheus ([prometheusLIR](#prometheusLIR))
* Grafana ([grafanaLIR](#grafanaLIR))

# end::eic-harvester-reference[]
