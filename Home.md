# How to configure Raspberry Pi 3 Hotspot
## Download network manager
Command line:

`sudo apt update`

`sudo apt install network-manager network-manager-gnome openvpn \openvpn-systemd-resolved network-manager-openvpn \network-manager-openvpn-gnome`

`sudo apt purge openresolv dhcpcd5`

`sudo ln -sf /lib/systemd/resolv.conf /etc/resolv.conf`

## Configure VNC

`sudo apt-get install tightvncserver`

`vnvserver :1`

Configure autostart for vnc server

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`

