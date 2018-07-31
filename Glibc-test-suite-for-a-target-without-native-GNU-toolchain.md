# Introduction
To run glibc test-suite on target without native toolchain we need to conform to a couple of requirements:

1. Host executes tests on target via SSH so we need to have SSH server up and running on target.
   Moreover we need to either enable paswordless login via SSH or install user's SSH key on target so that execution scripts may connect to target via SSH without asking user for entering pasword all the time (there're 5k+ tests).
   
2. Host's filesystem must be accessible from target.
   Moreover paths must match exactly on both devices (i.e. `/home/username/glibc-testsuite` in both cases must be available and contain exectly the same data) because tests are being built on the fly and immediately get executed via SSH.
   Thus we need to mount host's filesystem with glibc testsuite on target.

   We have at least 2 options here: SSHFS (since SSH server is already there) or NFS.

   Even though SSHFS should work just fine but NFS is supposed to be more reliable here as its entire support is implemented in the Linux kernel and we sort of know it works quite stable. That said NFS is a recommended way. SSHFS benefit is it might be use for mounting file-system of any remote machine which is accessible via SSH while NFS share must be explicitly set and made available.

3. The same user must be used on both host and target.
   I.e. whichever user runs `cross-test-ssh.sh` on host must be specified for SSH connection in the wrapper. Otherwise some tests will fail, for example see [posix/globtest](https://github.com/foss-for-synopsys-dwc-arc-processors/glibc/wiki/Glibc-tests-status#posixglobtest).

4. Some tests require much more memory than ~700 Mb we currently may use in DDR on HSDK.
   This could be easily worked-around with use of SWAP on either micro SD-card or USB flash-drive.

# Setting things up
We use Buildroot for building toolchain, Linux kernel and root file-system because it allows to build everything except Glibc tests itself in one run.

## Buildroot configuration
To change default settings use Buildroot's configuration utility such as `menuconfig`, `xconfig`, `nconfig` or `gconfig`.

The following options must be enabled:
 * `BR2_INSTALL_LIBSTDCPP` - Some Glibc tests require C++ cross-compiler and in its absence won't be built and executed. 
 * `BR2_PACKAGE_OPENSSH` - Host uses SSH connection for execution of tests on the target.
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
   sudo echo "/home/$USERNAME *(rw,all_squash,anonid=`id -u`,anongid=`id -g`)" > /etc/exports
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

### Mount host's filesystem on target

#### Create mounting point
Keep in mind that all paths must be the same on both host and target.
The most obvious mounting point would be your host user's home folder. 
```
mkdir -p /home/username
```

#### Mount host's file-system
 * Via NFS (recommended)
   ```
   mount -t nfs host_ip_address:/home/username /home/username -o nolock
   ```

 * Via SSHFS (if NFS-share is not available)
   ```
   sshfs -o idmap=user username@host_ip_address:/home/username /home/username
   ```

### Start Glibc test-suite on host
```
cd build/
make test-wrapper='__full_path_to__/scripts/cross-test-ssh.sh root@target_ip_address' xcheck
```

### Useful tips

#### On target
Use Google DNS which correctly resolves IPv6 names to addresses and thus `tst-getaddrinfo4` passes reliably:
```
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

#### On host
1. Get all available results while tests are still being executed:
   ```
   find . -type f -name '*.test-result' -exec cat {} \; > all-tests.txt
   ```

2. Count all passed tests:
   ```
   find . -type f -name '*.test-result' -exec cat {} \; | grep PASS | wc -l
   ```

3. Count all failed tests:
   ```
   find . -type f -name '*.test-result' -exec cat {} \; | grep FAIL | wc -l
   ```