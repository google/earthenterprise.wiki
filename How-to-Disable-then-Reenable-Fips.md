# Introduction

In circumstances where md5 cryptography is used, fips will prevent OpenGee from being built. When trying to build, a message similar to the following will display while trying to build

```bash
scons -j4 internal=1 build
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: *** [build] ValueError : error:060800A3:digital envelope routines:EVP_DigestInit_ex:disabled for fips
scons: building terminated because of errors.
```

The workaround in this situation is to first disable fips, build OpenGee, and then to enable fips. T

# Prerequisites
* OpenGee Source: https://github.com/google/earthenterprise.git
* El6/7
* grub2
* openssl 1.0.1+

# Disabling fips

Before beginning, make sure that fips is indeed enabled. 1 - enabled, 0 - disabled
```bash
$ sudo cat /proc/sys/crypto/fips_enabled
1
```

First remove all dracut-fips packages
```bash
$ sudo yum remove -y dracut-fips*
```

It is recommended that FIPS intramfs is backed up
```bash
$ sudo cp -p /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).backup
```

Then, recreate the initramfs file

```bash
$ sudo dracut -f
```

Now, disable ``fips=1`` from the kernel command line. Do this, by modifying command line of the current kernel in ``grub.cfg``. This is done by adding the option ``fips=0`` to the GRUB_CMDLINE_LINUX line in ``/etc/default/grub`` e.g.

``GRUB_CMDLINE_LINUX="console=tty0 crashkernel=auto console=ttyS0,115200"``

Would become

``GRUB_CMDLINE_LINUX="console=tty0 crashkernel=auto console=ttyS0,115200 fips=0"``

Now, after making the change to ``/etc/default/grub``, rebuild ``grub.cfg``

```bash 
$ sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

On UEFI machines, this would be done by:

```bash 
$ sudogrub2-mkconfig -o /boot/efi/EFI/<redhat or centos>/grub.cfg 
```

Reboot the system and then verify that fips has been disabled

```bash
$ cat /proc/sys/crypto/fips_enabled
0
```

# Enabling fips

First, check that fips is supported

```bash
$ openssl version
OpenSSL 1.0.2k-fips  26 Jan 2017
```
This sould be 1.0.1 and above

Then, check that fips is disabled

```bash
$ cat /proc/sys/crypto/fips_enabled
0
```

It is recommended that `df -h` and `blkid` are backed up

```bash
$ blkid > /var/tmp/blkid_bkp.bak
$ df -h > /var/tmp/df_bkp.bak
```

Now, make sure that `PRELINKING` is disabled in `/etc/sysconfig/prelink`. In other words, make sure that `PRELINKING=no` exists in the aforementioned file.

Then, make fips active on the kernel

```bash
$ sudo yum -y install dracut-fips-aesni dracut-fips
```

It is recommended that the current initramfs is backed up

```bash
$ sudo cp -p /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).backup
```

At this point, recreate the initramfs file

```bash
$ sudo dracut -f
```

Make sure that the `GRUB_CMDLINE_LINUX` line in `/etc/default/grib.cfg` contains `fips=1`

Rebuild grub.cfg

```bash
$ sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

On UEFI machines, this would be done in the following manner

```bash
$ grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg
```

Reboot and then confirm that fips has been enabled

```bash
$ cat /proc/sys/crypto/fips_enabled
1
```
