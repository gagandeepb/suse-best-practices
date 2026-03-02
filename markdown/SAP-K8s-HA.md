# tag::rancher-haproxy-preps[]
=== Preparation
To provide a highly available {rancher} setup, you need a load balancer for your {rancher} nodes.
If you already have a load balancer, you can use that to make {rancher} highly available.

If you do not plan to set up a highly available {rancher} cluster, you can skip this section.

# end::rancher-haproxy-preps[]

# tag::rancher-haproxy-install[]
#### Installing a `haproxy`-based load balancer

This section describes how to set up a custom load balancer using `haproxy`.

Set up a virtual machine or a bare metal server with {sles} and SUSE Linux Enterprise High Availability or use {sles4sap}. 
Install the `haproxy` package.

```bash
sudo zypper in haproxy
```

Create the configuration for `haproxy`.
Find an example configuration file for `haproxy` below and adapt for the actual environment.

```bash
sudo cat <<EOF > /etc/haproxy/haproxy.cfg 
global
  log /dev/log daemon
  maxconn 32768
  chroot /var/lib/haproxy
  user haproxy
  group haproxy
  daemon
  tune.bufsize 32768
  tune.ssl.default-dh-param 2048
  ssl-default-bind-ciphers ALL:!aNULL:!eNULL:!EXPORT:!DES:!3DES:!MD5:!PSK:!RC4:!ADH:!LOW@STRENGTH

defaults
  log     global
  mode    tcp
  option  log-health-checks
  option  log-separate-errors
  option  dontlog-normal
  option  dontlognull
  option  tcplog
  retries 3
  option  redispatch
  maxconn 10000
  timeout connect     5s
  timeout client     50s
  timeout server    450s

listen stats
  bind 0.0.0.0:80
  bind :::80 v6only
  stats enable
  stats uri     /
  stats refresh 5s

# access the kubernetes api
frontend kubeapi
  bind *:6443
  mode tcp
  default_backend kubeapibackend

# address to register new nodes
frontend rke2server
  bind *:9345
  mode tcp
  default_backend rke2serverbackend

backend kubeapibackend
  balance roundrobin
  server mynode1 192.168.122.20:6443 check
  server mynode2 192.168.122.30:6443 check
  server mynode3 192.168.122.40:6443 check


backend rke2serverbackend
  balance roundrobin
  server mynode1 192.168.122.20:9345 check
EOF 
```

Check the configuration file:
```bash
haproxy -f /path/to/your/haproxy.conf -c
```

Enable and start the `haproxy` load balancer:
```bash
sudo systemctl enable haproxy
sudo systemctl start haproxy
```

Do not forget to restart or reload `haproxy` if any changes are made to the haproxy configuration file.

# end::rancher-haproxy-install[]
