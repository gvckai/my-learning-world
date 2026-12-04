## /dev/mapper/RootVG-varVol    xfs       2.0G  556M  1.4G  28% /var
```
sudo lsblk
```
`NAME                 MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1              259:0    0   50G  0 disk
├─nvme0n1p1          259:1    0    1M  0 part
├─nvme0n1p2          259:2    0  122M  0 part /boot/efi
├─nvme0n1p3          259:3    0  488M  0 part /boot
└─nvme0n1p4          259:4    0 19.4G  0 part
  ├─RootVG-rootVol   253:0    0    6G  0 lvm  /
  ├─RootVG-swapVol   253:1    0    2G  0 lvm  [SWAP]
  ├─RootVG-homeVol   253:2    0  5.4G  0 lvm  /home
  ├─RootVG-varVol    253:3    0    2G  0 lvm  /var
  ├─RootVG-varTmpVol 253:4    0    2G  0 lvm  /var/tmp
  └─RootVG-logVol    253:5    0    2G  0 lvm  /var/log
`
## to extend the drive size
 ```
 sudo growpart /dev/nvme0n1 4
 ```
 ```
 sudo lvextend -L +30G /dev/RootVG/varVol
 ```
 ```
 sudo xfs_growfs /var
 ```
 ## /dev/mapper/RootVG-varVol    xfs        32G  776M   32G   3% /var
## Install Docker

```
sudo dnf -y install dnf-plugins-core
```
```
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```
```
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
```
sudo systemctl enable --now docker
```
```
usermod _aG docker ec2-user
```
```
exit and login again
```