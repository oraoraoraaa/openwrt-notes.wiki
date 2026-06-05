## Basic Networking

### Disable IPV6

```bash
# 1. Disable IPv6 on LAN and WAN
uci set network.lan.ipv6=0
uci set network.wan.ipv6=0
uci set network.lan.delegate="0"

# 2. Delete DHCPv6 and Router Advertisements
uci -q delete dhcp.lan.dhcpv6
uci -q delete dhcp.lan.ra

# 3. Commit changes
uci commit network
uci commit dhcp

# 4. Stop and disable the odhcpd daemon
/etc/init.d/odhcpd disable
/etc/init.d/odhcpd stop

# 5. Restart network to apply
/etc/init.d/network restart
```