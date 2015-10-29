# Getting Started

You need the following packages installed on the recovery VM:
* qemu
* build-essential
* e2fsprogs-devel
* e2fslibs-dev

Install `extundelete` from SourceForge

`wget https://sourceforge.net/project/platformdownload.php?group_id=260221`

# Attaching Disk Image

Identify which vmdk file you need to recover from `/Users/gordonguthrie/VirtualBox VMs/riak_something_23432423432/box-disk1.vmdk` and copy it to `~/vagrant_data/disk_recovery`

Run this command to mount the image
`sudo qemu-nbd -c /dev/nbd0 ~/vagrant_data/disk_recovery/box-disk1.vmdk`

You may need to configure ndb on the fly with before hand
`sudo modprobe nbd max_part=16`

Then run extundelete with commands like:
`sudo extundelete --restore-directory /home/vagrant/ -o restore /dev/nbd0p1`

which will create a new dir restore in your cwd and restore to that
