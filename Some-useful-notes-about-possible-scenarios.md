## Some useful notes about possible scenarios


```
#create key file
truecrypt --create-keyfile /etc/disk.key
#create container
truecrypt --volume-type=normal -c /dev/sda1

#map (attach) container
truecrypt --filesystem=none --slot=1 /dev/da0p4
truecrypt --filesystem=none --slot=1 /dev/gptid/09353f9f-c554-11e1-8897-5c260a0e9ee6
# find where is it attached
truecrypt -l


# format filesystem inside container
mkfs.ext4 /dev/mapper/truecrypt1
zpool create -O mountpoint=none backup

#import Zpool
zpool import backup

zfs send -i zroot-n/test@2014-06-29 zroot-n/test@2014-07-03 | zfs recv -F backup/test
zfs send -v -i zroot-n/home@2014-06-29 zroot-n/home@2014-07-03 | zfs recv -v -F backup/home
zfs send -v -i zroot-n/home/vic@2014-06-29 zroot-n/home/vic@2014-07-03 | zfs recv -v -F backup/home/vic

zpool export backup
truecrypt -l
truecrypt -d /dev/da0p4


################## on linux ######################
truecrypt --filesystem=none --slot=1 /dev/sdb4
zpool import backup
zfs send -v -i backup/test@2014-06-29 backup/test@2014-07-03 | zfs recv -v -F  rpool/test
zfs send -v -i backup/home@2014-06-29 backup/home@2014-07-03 | zfs recv -v -F  rpool/home
zfs send -v -i backup/home/vic@2014-06-29 backup/home/vic@2014-07-03 | zfs recv -v -F  rpool/home/vic

zpool export backup
truecrypt -l
##############################################
/usr/local/etc/rc.d/fusefs onestart
truecrypt --filesystem=none --slot=1 /dev/da0p4

 zfs snapshot -r zroot-n/home@`date "+%Y-%m-%d"`
 zfs snapshot -r zroot-n/test@`date "+%Y-%m-%d"`
 
 
 zfs send -v -i zroot-n/test@2014-07-03 zroot-n/test@2014-07-08 | zfs recv -v -F backup/test
 zfs send -v -R -i zroot-n/home@2014-07-03 zroot-n/home@2014-07-08 | zfs recv -v -F backup/home
 zpool export backup
 truecrypt -l
 
 #############################################################
 zfs list -H -t snapshot -o name -s name
 ```
