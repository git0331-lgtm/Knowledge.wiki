```csharp
sudo vi /etc/netplan/00-installer-config.yaml
# 静的IP
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4

# DHCP
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true


sudo vi /etc/hosts
192.168.1.100   myserver.local


sudo netplan apply