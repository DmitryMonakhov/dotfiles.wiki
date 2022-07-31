# Work with hard disk
## 1. LVM
### create LV
```
lvcreate -n LV_NAME -l 100 %FREE VG_NAME
mkfs.ext4 /dev/mapper/LV_NAME
resize2fs /dev/mapper/LV_NAME
```
### reduce LV
```
umount /opt
lvreduce -L 1G -r /dev/mapper/X--vg-opt
resize2fs /dev/mapper/LV_NAME
```
### rename VG
```
vgrename actualName NewName
Edit /etc/fstab and replace the old name with the new one
Edit /etc/initramfs-tools/conf.d/resume and replace the old name with the new one
Edit /boot/grub/grub.cfg and replace the old name with the new one
files=(/etc/fstab /etc/initramfs-tools/conf.d/resume /boot/grub/grub.cfg)
new_lv_name=(hostname -s) | sed "s/-/--/g"
for i in $files; do sed -i "s/CHANGE--HOSTNAME/$new_lv_name/g"; done
```
### rebuild an initramfs
```
update-initramfs -u -k all
reboot
```
### useful links
https://www.thegeekdiary.com/centos-rhel-7-how-to-rename-the-volume-group-for-root-and-swap/
https://habr.com/ru/company/cloud_mts/blog/679176/
```
lsblk -o NAME,FSTYPE,LABEL,MOUNTPOINT,SIZE
```
## 2. MBR
### add new hdd without rebooting
```
ls /sys/class/scsi_host
echo "- - -" > /sys/class/scsi_host/host0/scan
fdisk -l
tail -f /var/log/message
fdsik /dev/sdX
n -> p -> 1
t -> 8e -> w
vgextend VG_NAME /dev/sdX1
```
### expand curent hdd without rebooting
```
ls -l /sys/class/scsi_device/
echo 1 > /sys/class/scsi_device/0\:0\:0\:0/device/rescan
  ||
ls -l /sys/class/block
echo 1 > /sys/class/block/sdX/device/rescan
parted /dev/sda print free
parted /dev/sda2 resizepart 2 100%
parted /dev/sda2 resizepart 5 100%
pvresize /dev/sda5
```
## 3. GPT
```
gdisk /dev/sdX
i -> save "Partition GUID code (Linux LVM)" and "Partition unique GUID"
d -> n -> insert Partition GUID code (Linux LVM) -> x -> c -> insert "Partition unique GUID"
partprobe
```