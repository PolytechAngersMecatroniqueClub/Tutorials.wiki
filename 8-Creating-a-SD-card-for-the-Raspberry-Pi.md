This is the method detailed here : https://medium.com/platformer-blog/creating-a-custom-raspbian-os-image-for-production-3fcb43ff3630.
It is assumed you have an SD card with your custom parametrized OS to want to copy/save, and you use a computer running Ubuntu (18.04 in my case).

# Clone the full sd card
Plug the SD card into your computeur.
## Find out the name of the mount
Use the command 
```
sudo fdisk -l
```
to find out the name of the SD card. You should have something like:
```Device         Boot  Start      End  Sectors  Size Id Type
/dev/mmcblk0p1 *      8192   270335   262144  128M  c W95 FAT32 (LBA)
/dev/mmcblk0p2      270336 62332927 62062592 29,6G 83 Linux```
or 
```Device         Boot  Start      End  Sectors  Size Id Type
/dev/sdba1 *      8192   270335   262144  128M  c W95 FAT32 (LBA)
/dev/sdba2      270336 62332927 62062592 29,6G 83 Linux```
but you do not want
```
/dev/loop
```
It may means that the SD card is not plugged into the computer.