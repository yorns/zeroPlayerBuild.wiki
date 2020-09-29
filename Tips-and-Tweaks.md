# Reenter a docker repository

In case, there is a docker image available (created befor) and the workdir is available as well.

Then this is the way to reaccess this repository:

```
cd docker
export WORKDIR=$HOME/tmp/workdir/
docker run --rm -it -v $WORKDIR:/workdir crops/poky --workdir=/workdir
```
then docker is started.
Update the image and rebuild:
```
repo sync
. setup-environment
bitbake zero-image
```

voila!

# Compile for a different Raspberry Version than Pi Zero

This is a bit tricky, as the docker image has no **vi** available.

On another terminal (example):
```
cd $HOME/tmp/workdir/build/conf
vim local.conf
```

search within the file for this line:
```
MACHINE ??= "raspberrypi0-wifi"
```
and change the machine to whatever is needed (raspberrypi, raspberrypi2 ...).

On docker environment again:
```
bitbake zero-image
```
DONE!

Hint: The image is now available under a different link!

# Resize root file system to sd card maximum (linux)

easiest way is to use gparted

starting gparted
```
sudo su
gparted
```
resize the ext3 partition (left click)

on the first image start, the partition might be checked by the system with **fsck**

Tip: do not forget to start the process (green checkmark)

![](https://github.com/yorns/images/blob/master/gparted_3.png)
