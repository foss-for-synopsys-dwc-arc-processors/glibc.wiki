Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [Introduction](#introduction)
   * [Setting things up](#setting-things-up)
      * [Buildroot configuration](#buildroot-configuration)
      * [Linux kernel configuration](#linux-kernel-configuration)
      * [Glibc rebuild](#glibc-rebuild)
      * [NFS server setup on host](#nfs-server-setup-on-host)
      * [Target board setup](#target-board-setup)
         * [Generic preparations](#generic-preparations)
         * [Mount host's filesystem on target](#mount-hosts-filesystem-on-target)
            * [Create mounting point](#create-mounting-point)
            * [Mount host's file-system](#mount-hosts-file-system)
   * [Glibc test-suite execution](#glibc-test-suite-execution)
   * [Useful tips](#useful-tips)
      * [On target](#on-target)
         * [Use Google DNS server on target](#use-google-dns-server-on-target)
         * [USe swap partition on micro SD-card or USB flash-drive](#use-swap-partition-on-micro-sd-card-or-usb-flash-drive)
      * [On host](#on-host)
         * [Add timeout for frozen tests in the executor script](#add-timeout-for-frozen-tests-in-the-executor-script)
         * [Information about tests being executed](#information-about-tests-being-executed)

# Introduction
Glibc test-suite was created in assumption that it will be run natively (i.e. on the same host where it was built) and even though now there's a way to run tests on remote target we still need to mimic "native" execution. For that we need:

* Use the same user on both host and target.
  I.e. whichever user runs `cross-test-ssh.sh` on host must be specified for SSH connection in the wrapper. Otherwise some tests will fail, for example see [posix/globtest](https://github.com/foss-for-synopsys-dwc-arc-processors/glibc/wiki/Glibc-tests-status#posixglobtest).

* Host's file-system must be accessible from target.
  Moreover paths must match exactly on both devices (i.e. `/home/username/glibc-testsuite` in both cases must be available and contain exactly the same data) because tests are being built on the fly and immediately get executed via SSH.
  Thus we need to mount host's filesystem with glibc testsuite on target.

  We have at least 2 options here: NFS or SSHFS.

  Even though SSHFS should work just fine but NFS is supposed to be more reliable here as its entire support is implemented in the Linux kernel and we sort of know it works quite stable. That said NFS is a recommended way. SSHFS benefit is it might be use for mounting file-system of any remote machine which is accessible via SSH while NFS share must be explicitly set and made available.

Additionally since we're are talking about remote execution (host drives the whole process) we need to have SSH server on target so that host may login onto target and execute tests or special scripts.

Also note that some tests require much more memory than ~700 Mb we currently may use in DDR on HSDK. Fortunately this could be easily worked-around with use of SWAP on either micro SD-card or USB flash-drive.

# Setting things up
We use Buildroot for building toolchain, Linux kernel and root file-system because it allows to build everything except Glibc tests itself in one run.

## Buildroot configuration
To change default settings use Buildroot's configuration utility such as `menuconfig`, `xconfig`, `nconfig` or `gconfig`.

The following options must be enabled:
 * `BR2_INSTALL_LIBSTDCPP` - Some Glibc tests require C++ cross-compiler and in its absence won't be built and executed. 
 * `BR2_PACKAGE_OPENSSH` - Host uses SSH connection for execution of tests on the target.
 * `BR2_PACKAGE_NTP_NTPDATE` - Used to setup correct date and time on target so that user passwords are not treated as expired.
 * `BR2_TOOLCHAIN_GLIBC_GCONV_LIBS_COPY` - Copies `gconv` libraries on target, that's required for some tests (see [iconv/test-iconvconfig](https://github.com/foss-for-synopsys-dwc-arc-processors/glibc/wiki/Glibc-tests-status#iconvtest-iconvconfig))
 * `BR2_PACKAGE_SSHFS` - [Optional] If SSHFS will be used for mounting host's file-system corresponding utilities must be built and installed on target.

## Linux kernel configuration
If Linux kernel gets built by Buildroot it's possible to change kernel's configuration as usual but starting configuration utility by a special Buildroot's target this way:
```
make linux-menuconfig
```

The following options are required:
 * `CONFIG_NFS_FS` - Required to mount NFS share on target
 * `CONFIG_FUSE_FS` - [Optional] required if host's file-system will be mounted via SSHFS
 * `CONFIG_SWAP` - [Optional] required if SWAP partition will be used to extend available memory

## Glibc rebuild
Even though that looks pretty strange but there's a need to rebuild Glibc from scratch after everything was already built by Buildroot. That's because Glibc's configuration scripts check availability of C++ compiler and if it is not found some tests later-on won't be built and run. And essentially at the time og initial Glibc compilation C++ compiler is not yet built even if it is "enabled" in Buildroot with mentioned above `BR2_INSTALL_LIBSTDCPP`.

Anyways this is as simple as: `make glibc-dirclean && make`

## NFS server setup on host

1. Configure exports (in `/etc/exports`):
   ```
   sudo echo "/home/$USERNAME *(rw,all_squash,anonuid=`id -u`,anongid=`id -g`)" > /etc/exports
   ```
   Note `all_squash` and `anonuid`/`anongid` are required for mapping target's user to you user on host.

   Otherwise use of `no_root_squash` is very dangerous as target's root will be treated as a root on your host and it:
      * Might be really harmful to your system
      * Target will generate files on host's filesystem owned by host's `root` user so if glibc's testsuite is executed by normal user test results won't be accessible for it. And idea to run testsuite by local `root` is very dangerous so please don't do that!

2. Start NFS server
   ```
   sudo systemctl start nfs
   ```
3. Open NFS and RPC-BIND ports in firewall
   ```
   firewall-cmd --permanent --add-service=nfs
   firewall-cmd --permanent --add-service=rpc-bind
   firewall-cmd --reload
   ```

## Target board setup

Now when everything is built on host and ready for execution we need to start built Linux kernel on target and do some preparatory steps:

### Generic preparations
1. Make sure Ethernet interface is up and running:
   ```
   udhcpc
   ```

2. Set correct date and time (for that we need to have working internet connection already):
   ```
   ntpdate
   ```

3. Create `home` folder, otherwise on user creation its home folder won't appear:
   ```
   mkdir /home
   ```

4. Create a user. Note it's required to have on target the same user as on host so let's create one:
   ```
   adduser username
   ```

5. Install public key on target
   Now to let host to connect to the target's SSH server without asking user for password (otherwise user will need to enter password for all 5000+ tests) it's required to install host user's public key.
   We'll do it with help of `ssh-copy-id` on host:
   ```
   ssh-copy-id -i ~/.ssh/id_rsa.pub 10.42.0.100
   ```
   where `10.42.0.100` is target's IP-address.

### Mount host's filesystem on target

#### Create mounting point
Keep in mind that all paths must be the same on both host and target.
The most obvious mounting point would be Glibc's source folder.

Note if Glibc was built as a part of Buildroot then it will be an output of `realpath output/build/glibc-xxx` command:
```
mkdir -p /__full_path_to_glibc_source__
```

#### Mount host's file-system
 * Via NFS (recommended)
   ```
   mount -t nfs 10.42.0.1:/__full_path_to_glibc_source__ /__full_path_to_glibc_source__ -o nolock
   ```

 * Via SSHFS (if NFS-share is not available)
   ```
   sshfs -o idmap=user,allow_other username@10.42.0.1:/__full_path_to_glibc_source__ /__full_path_to_glibc_source__
   ```
Note `10.42.0.1` here is host's IP-address.

# Glibc test-suite execution
As already mentioned the whole process is controlled from host. It's important to note that tests are being built right before execution.

Before execution of tests we need to `cd` into `build` folder of `glibc`.
Note if Glibc was built as a part of Buildroot then we need to `cd` into `output/build/glibc-xxx/build/`.

Then start execution of entire test-suite:
```
make test-wrapper='/__full_path_to_glibc_source__/scripts/cross-test-ssh.sh 10.42.0.100' xcheck
```

# Useful tips

## On target

### Use Google DNS server on target
Some proxy DNS servers might not resolve names to IPv6 addresses, see [posix/tst-getaddrinfo4](https://github.com/foss-for-synopsys-dwc-arc-processors/glibc/wiki/Glibc-tests-status#posixtst-getaddrinfo4).

For that execute: `echo "nameserver 8.8.8.8" > /etc/resolv.conf`

### USe swap partition on micro SD-card or USB flash-drive
Since some tests require more than 1Gb of memory on platforms with limited amount of RAM swap partition might be a viable option.

1. Make sure `CONFIG_SWAP` is enabled in Linux kernel configuration
2. Create "Linux swap" partition on micro SD-card or USB flash-drive (for simplicity do it on host system)
3. Insert SD-card or USB flash-drive with swap partition into HSDK and enable swap:
   ```
   mkswap /dev/mmcblk0p3
   swapon -a -e /dev/mmcblk0p3
   ```
   where `/dev/mmcblk0p3` is swap partition. In that example MMC's 3-rd partition was used. If one wants to use USB for that use `/dev/sda3` for its third partition.
## On host
### Add timeout for frozen tests in the executor script
Change the last line of the file `scripts/cross-test-ssh.sh` to:
```
timeout --foreground 20m $ssh "$host" /bin/sh -c "$full_command"
```
### Information about tests being executed
These scripts should be executed in Glibc's `build` folder.

* Get all currently available results:
  ```
  find . -type f -name '*.test-result' -exec cat {} \; > results.txt
  ```
* Count all passed tests:
  ```
  find . -type f -name '*.test-result' -exec cat {} \; | grep PASS | wc -l
  ```
* Count all failed tests:
  ```
  find . -type f -name '*.test-result' -exec cat {} \; | grep FAIL | wc -l
  ```