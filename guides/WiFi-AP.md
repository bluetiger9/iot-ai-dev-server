# WiFi Access Point with Isolated Clients

We can add wireless connectivity to the ZimaBoard 2 using a WiFi USB adapter, preferably with support for Access Point (AP) mode. The device I used was a dual-band WiFi 6 USB adapter based on the Realtek RTL8812 chipset.

To set up and WiFi Access Point we will use **hostapd**. In `/etc/hostapd/hostapd.conf` we configure a new wireless network with a SSD or passphrase. The WiFi network can be either a 2.4GHz or 5GHz network (one at a time).

```
# Interface
interface=wlxfc221c40513e     # replace this with your WiFI interface
driver=nl80211

# WiFi settings
# a = 5GHz, g = 2.4GHz
# pick a clean channel for 5GHz
ssid=IoT-Network
hw_mode=a
channel=36
country_code=US
ieee80211n=1
ieee80211ac=1
wmm_enabled=1

# Security
auth_algs=1
wpa=2
wpa_passphrase=your-password
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP

# Client isolation — WiFi clients cannot talk to each other
ap_isolate=1

# Bridge onto existing IoT subnet (same as enp2s0)
bridge=br-iot-wifi
```

The Access Point will use the `br-iot-wifi` network defined in the NetPlan config. It will use PiHole as the DHCP and DNS servers and depending on the configuration it will provide limited internet access.
```
  bridges:
    br-iot-wifi:
      interfaces: []                  # WiFi joins via hostapd bridge=
      addresses: [192.168.11.1/24]
      dhcp4: false
      parameters:
        stp: false
        forward-delay: 0
```