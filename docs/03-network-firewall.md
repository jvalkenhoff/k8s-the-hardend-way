## 3.1 Network Cutover
Install:
```
DEBIAN_FRONTEND=noninteractive apt install -y iptables iptables-persistent netfilter-persistent systemd-resolved dnsutils -y
```
### 3.1.1 Configure `systemd-networkd`
make sure the following folder exists:
```
mkdir -p /etc/systemd/network
```

Create a `.network` file for each of the node's primary interface. you can check this with:
```
ip addr show
```

Look for the NIC with the correct IP:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: ens32: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:53:03:59 brd ff:ff:ff:ff:ff:ff
    altname enp2s0
    inet 172.31.88.10/28 brd 172.31.88.15 scope global ens32
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fe53:359/64 scope link
       valid_lft forever preferred_lft forever
```

In this case, it is `ens32`. So you would create `/etc/systemd/network/ens32.network`

**controlplane**
```bash
cat > /etc/systemd/network/ens32.network <<'EOF'
[Match]
Name=ens32

[Network]
DHCP=no
Address=172.31.88.10/28
Gateway=172.31.88.2
DNS=172.31.88.2
EOF
```

**node01**
```bash
cat > /etc/systemd/network/ens32.network <<'EOF'
[Match]
Name=ens32

[Network]
DHCP=no
Address=172.31.88.11/28  
Gateway=172.31.88.2  
DNS=172.31.88.2
EOF
```

**node02**
```bash
cat > /etc/systemd/network/ens32.network <<'EOF'
[Match]
Name=ens32

[Network]
DHCP=no
Address=172.31.88.12/28  
Gateway=172.31.88.2  
DNS=172.31.88.2
EOF
```

Enable `systemd-networkd`:
```
systemctl enable --now systemd-networkd
```

---
### 3.1.2 Configure  `systemd-resolved`
```
mkdir -p /etc/systemd/resolved.conf.d
```

Create a `.conf` file for all the nodes. This file will be the same across all nodes. Create `/etc/systemd/resolved.conf.d/dns_servers.conf`
```bash
cat > /etc/systemd/resolved.conf.d/dns_servers.conf <<'EOF'
[Resolve]
DNS=172.31.88.2
Domains=k8s.local
DNSSEC=no
DNSStubListener=yes
LLMNR=no
MulticastDNS=no
EOF
```

Enable `systemd-resolved`:
```
systemctl enable --now systemd-resolved
```

> [!NOTE]
> Disabling LLMNR is important because it opens a port on all interfaces. For personal use this is fine, for a hardened server it should be turned off. You can check with `ss -plntu`. At this stage, you should see no other ports open other than 53 and 22.

### 3.1.3 Neutralize ifupdown
Don't turn it off yet. This comments out the current config for `ifupdown`. This prevents loading the config on reboot.
```
sed -i 's/^/#/' /etc/network/interfaces 
```

Do **not** run `ifdown`.

Perform a reboot
```
reboot
```

Why reboot?
- `ifupdown` never comes up
- `networkd` takes over

After the reboot, SSH back into the Node. Stop and disable the traditional Debian networking and NetworkManager:
```
systemctl disable networking
```
### 3.1.4 Verify
Inside the VM:
```
networkctl status ens32
```

Look for these lines:
```
Network File: /etc/systemd/network/10-ens32.network
State: routable (configured)
Online state: online
Address: 172.31.88.10
Gateway: 172.31.88.2
DNS: 172.31.88.2
```

```
resolvectl status
```

Should output:
```
Link 2 (enp1s0)
    Current Scopes: DNS LLMNR/IPv4 LLMNR/IPv6
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 172.31.88.2
       DNS Servers: 172.31.88.2
```

From your the host system, check ping:
```
ping <node-ip>
```

From each node itself, verify:
```
ping -c 3 172.31.88.1
ping -c 3 172.31.88.2
ping -c 3 deb.debian.org
curl -I https://deb.debian.org
resolvectl query deb.debian.org
```

Check that DNS resolution works:
```
dig google.com @127.0.0.53
```

If this fails, double-check `/etc/resolv.conf` and `systemd-resolved` status:
```
systemctl status systemd-resolved
```
