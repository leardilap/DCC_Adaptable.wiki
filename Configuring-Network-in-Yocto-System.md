in order to have a ssh connection to the de2i development board, we need to assign either a fixed IP address in the LAN network, or having the WIFI turn on automatically after reboot. 

when using the fixed IP we can always connect to the same address and not have any problem in identifying which address is our device. 

Additionally, it is also good practice to create a short cut in the ssh config file, and finally a script that allows us to remove the local connection from the default gateway so that if we are using a laptop, internet traffic goes via WIFI and only the ssh to the dev board through the LAN network.

### /etc/network/interfaces

```
# /etc/network/interfaces -- configuration file for ifup(8), ifdown(8)
 
# The loopback interface
auto lo
iface lo inet loopback

# Wireless interfaces
auto wlan0

iface wlan0 inet static
	#pre-up wpa_supplicant -Dwext -iwlan0 -c /etc/wpa_supplicant.conf -B
	#down killall wpa_supplicant
	address 192.168.2.11
	netmask 255.255.255.0
	network 192.168.2.1
	broadcast 192.168.2.255
	gateway 192.168.2.1
	#wpa-ssid WIFI_NET_NAME
	#wpa-psk WIFI_NET_PASSWORD
	#wireless_mode managed
	#wireless_essid any
	#wpa-driver wext
	#wpa-conf /etc/wpa_supplicant.conf

iface atml0 inet dhcp

# Wired or wireless interfaces
auto eth0
iface eth0 inet static
	address 10.10.10.10
	netmask 255.255.255.0
	network 10.10.10.1

iface eth1 inet dhcp

# Ethernet/RNDIS gadget (g_ether)
# ... or on host side, usbnet and random hwaddr
iface usb0 inet static
	address 192.168.2.11
	netmask 255.255.255.0
	network 192.168.2.1
	gateway 192.168.2.1

# Bluetooth networking
iface bnep0 inet dhcp

post-up /home/root/wlanON.sh
```

### /home/root/wlanON.sh 

```
#!/bin/sh

ifdown wlan0
ifup wlan0

```

### /etc/wpa_supplicant.conf

```
ctrl_interface=/var/run/wpa_supplicant
ctrl_interface_group=0
update_config=1
eapol_version=1
ap_scan=1
fast_reauth=1

network={
	ssid="WIFI_NET_NAME"
	psk="WIFI_NET_PASSWORD"
}
```   

## Notes on the Network configuration

In the previous files it is shown the configuration necessary for either turning on the WIFI after reboot and have ssh connection wireless to the board, as well as by using a crossover network cable directly to the DE2i Board.

However, the wireless option was not always reliable and sometimes the WIFI module wasn't turning on properly so it was necessary to access the board either with the LAN setting or by connecting directly a keyboard and screen. Therefore __it is recommended to use only the LAN configuration__

## Configuring Shortcut for ssh connection

In your host computer simply add to your .ssh/config file the following lines 

```
Host=de2i
Hostname=192.168.2.11
User=root

Host=de2il
Hostname=10.10.10.10
User=root
```

As mentioned previously I mostly use the de2il connection by doing `ssh de2il`

  
