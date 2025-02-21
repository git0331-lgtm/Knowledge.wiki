```csharp
sudo vi /etc/network/interfaces
# 静的IP
auto eth0
iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1

# DHCP
auto eth0
iface eth0 inet dhcp


sudo vi /etc/hosts
192.168.1.100   myserver.local


sudo systemctl restart networking