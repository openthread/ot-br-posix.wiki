NAT64
=====

OTBR uses [tayga](http://www.litech.org/tayga/) to provide NAT64 and iptables to do NAT44. This page assume the environment is [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/).

Tayga
-----

### Parameters

name|description
------|----
prefix|A /96 or bigger prefix is required to map the whole IPv4 to IPv6, required because Tayga provides stateless NAT64.
ipv6-addr|A IPv6 address, required because Tayga act as IPv6 router
ipv4-addr|A IPv4 address, required because Tayga act as IPv4 router
dynamic-pool|A IPv6 network, required to allow Tayga map IPv6 to IPv4.

### Simple configure

Assuming we have full control to `192.168.0.0/16`, configure as following,

* Set `prefix` to the Well-Known Prefix `64:ff9b::/96`
* Set `ipv6-addr` to an IPv6 address not included in `prefix`, e.g. `fdaa:bb:1::1`
* Set `dynamic-pool` to an IPv4 network, e.g., the default `192.168.255.0/24`
* Set `ipv4-addr` to an IPv4 address in `dynamic-pool`, e.g. the default `192.168.255.1`

Enable IPv4 and IPv6 forwarding by:

```sh
$ echo 1 | sudo tee /proc/sys/net/ipv6/conf/all/forwarding
$ echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

Restart Tayga service,

```sh
$ sudo systemctl restart tayga
```

### Support IPv4 private networks

Using the Well-Known Prefix `64:ff9b::/96` cannot allow Thread network access private IPv4 networks. To support private networks,

* Choose `prefix` from your site's IPv6 addresses range. e.g. `fdaa:bb:ffff::/96`
* `ipv6-addr` is optional, because Tayga can generate one.

NAT44
------

In case the `dynamic-pool` for Tayga is private, NAT44 is required to allow Thread network to access public IPv4 network. Suppose the uplink is `eth0`.

```sh
$ sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```