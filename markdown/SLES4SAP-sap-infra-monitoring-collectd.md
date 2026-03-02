# tag::collectd-general[]

##### `collectd` - System information collection daemon
[`collectd`](https://collectd.org/) is a small daemon which collects system information periodically and provides mechanisms to store and monitor the values in a variety of ways.

# end::collectd-general[]

# tag::collectd-impl[]

### `collectd`

The `collectd` packages can be installed from the SUSE repositories as well. For the example at hand, we have used a newer version from the openSUSE repository.

Create a file `/etc/zypp/repos.d/server_monitoring.repo` and add the following content to it:
**Content for /etc/zypp/repos.d/server_monitoring.repo**

```specialchars
[server_monitoring]
name=Server Monitoring Software (SLE_15_SP3)
type=rpm-md
baseurl=https://download.opensuse.org/repositories/server:/monitoring/SLE_15_SP3/
gpgcheck=1
gpgkey=https://download.opensuse.org/repositories/server:/monitoring/SLE_15_SP3/repodata/repomd.xml.key
enabled=1
```

Afterward refresh the repository metadata and install `collectd` and its plugins.

```specialchars
# zypper ref
# zypper in collectd collectd-plugins-all
```

Now the `collectd` must be adapted to collect the information you want to get and export it in the format you need.
For example, when looking for network latency, use the ping plugin and expose the data in a Prometheus format.

**Configuration of collectd in /etc/collectd.conf (excerpts)**

```specialchars
...
LoadPlugin ping
...
<Plugin ping>
        Host "10.162.63.254"
        Interval 1.0
        Timeout 0.9
        TTL 255
#       SourceAddress "1.2.3.4"
#       AddressFamily "any"
        Device "eth0"
        MaxMissed -1
</Plugin>
...
LoadPlugin write_prometheus
...
<Plugin write_prometheus>
        Port "9103"
</Plugin>
...
```

Uncomment the `LoadPlugin` line and check the `<Plugin ping>` section in the file.

Modify the `systemd` unit that `collectd` works as expected. First, create a copy from the system-provided service file.
```specialchars
# cp /usr/lib/systemd/system/collectd.service /etc/systemd/system/collectd.service
```

Second, adapt this local copy.
Add the required `CapabilityBoundingSet` parameters in our local copy `/etc/systemd/system/collectd.service`.
```specialchars
...
# Here's a (incomplete) list of the plugins known capability requirements:
#   ping            CAP_NET_RAW
CapabilityBoundingSet=CAP_NET_RAW
...
```

Activate the changes and start the `collectd` function.
```specialchars
# systemctl daemon-reload
# systemctl enable --now collectd
```

All `collectd` metrics are accessible at port 9103.

With a quick test, you can see if the metrics can be scraped.
```specialchars
# curl localhost:9103/metrics
```

# end::collectd-impl[]
