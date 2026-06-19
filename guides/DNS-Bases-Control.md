# DNS Based Access Control

With the above setup devices are still open to access anything on the public internet. We can see in the PiHole logs, and we can block hosts based on DNS block lists. However, devices can still connect to IP addresses directly.

If we want to make the setup a bit more restrictive, we host name based access control using IP set integration in PiHole. How this works is:
1. IP set based access control is set up in UFW / iptables. Initially all IP-s are blocked.
2. PiHole / dnsmasq is configured to control IP set as follows:
for allowed host names PiHole will add the resolved IP-s to the IP set, therefore allowing connections to the hosts
for blocked host names no IP set entry is added, therefore the connection will be blocked

To set this up:
1. Create new IP set called `iot-allowed`
```
$ sudo ipset create iot-allowed hash:ip timeout 3600 hashsize 4096 maxelem 65536
```

2. Add UFW rules in `/etc/ufw/before.rules`:

```
# IoT → WAN: only port 443 to DNS-resolved IPs
-A ufw-before-forward -i enp2s0 -o enp1s0 \
-p tcp --dport 443 \
-m set --match-set iot-allowed dst \
-j ACCEPT

# WiFi IoT → WAN: same rules
-A ufw-before-forward -i br-iot-wifi -o enp1s0 \
-p tcp --dport 443 \
-m set --match-set iot-allowed dst \
-j ACCEPT

# Block everything else from IoT to WAN
-A ufw-before-forward -i enp2s0 -o enp1s0 -j DROP
-A ufw-before-forward -i br-iot-wifi -o enp1s0 -j DROP
```

3. Configure PiHole / dnsmasq to populate IP set in `/opt/iotroute/dnsmasq/99-ipset.conf`:
```
# Add allowed domains to ipset
ipset=/#/iot-allowed
Note: to make the IP set changes persistent we can create this SystemD service:
/etc/systemd/system/pihole-ipset.service:
[Unit]
Description=Initialize Pi-hole IPSet for UFW
Before=network-pre.target ufw.service
Wants=network-pre.target

[Service]
Type=oneshot
RemainAfterExit=yes
# Creates the set with the 24-hour expiration timeout we configured earlier
ExecStart=/sbin/ipset create iot-allowed hash:ip timeout 3600 hashsize 4096 maxelem 65536
ExecStop=/sbin/ipset destroy iot-allowed

[Install]
WantedBy=multi-user.target
```
and run the following command to enable it:
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now pihole-ipset.service
```