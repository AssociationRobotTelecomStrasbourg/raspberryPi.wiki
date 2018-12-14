# Raspberry Pi

## SSH with an Ethernet cable
Begin to enable ssh on remote raspberry pi and your local computer.
```
sudo systemctl enable sshd.service
```

### Remote
Modify Raspberry IP with the dhcp file `/etc/dhcpcd.conf` and add
```
interface eth0
static ip_address=10.0.0.20/24
```
### Local
On your computer catch your Ethernet name interface with `ip ad show`. It could be `ethX` or `enp2s0`. Now modify `/etc/dhcpcd.conf` too.
```
interface enp2s0 
static ip_address=10.0.0.10/24
```

## Open a window on a remote X display 

Connect to the Raspberry with
```
ssh -XY <user>@<ip>
```
