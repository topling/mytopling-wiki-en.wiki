> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Stand-Alone-Deploy-RHEL8)

This document is the process of deploying the stand-alone version of MyTopling on the RHEL8 series system.

The demonstration environment of this document uses AlmaLinux 8 of the RedHat series to operate on a real machine, and is compatible with Alibaba Cloud Linux 3 and Rocky Linux 8.

The RHEL8 version binary package compiled according to [this document](Build-MyTopling-RHEL8) is used in this document.

To use the CentOS 7 version of MyTopling, please refer to [this document](Stand-Alone-Deploy-CentOS7).

See [this document](Classic-MySQL-Master-Slave-RHEL8) for the cluster version that supports distributed Compact.

If conditions permit, it is recommended to use a new version of the operating system such as Almalinux 8 / RockyLinux 8.

## 1. Prerequisites

```bash
sudo yum install yum-utils -y
# for powertools, RHEL8 needs to configure the corresponding registry to install gflags
sudo yum config-manager --set-enabled powertools
sudo yum install libaio gflags libcurl liburing
sudo yum install -y snappy zlib bzip2 lz4
```
If it is lower than 5.14, you can use the following command to upgrade:
```bash
sudo yum install elrepo-release -y
# Note that after installing the kernel, modify the default kernel and restart
sudo yum -y --disablerepo="*" --enablerepo="elrepo-kernel" install kernel-ml
```
The command to modify the default start-up kernel:
```bash
# View the list of installed kernels
grubby --info=ALL | grep -E "^kernel|^index"
# Modify the default kernel according to the list printed in the previous article, the latest installed kernel is generally 0
grubby --set-default-index=<new_kernel_index>
reboot
```

**Note 1**: Every time `yum update` updates `kernel`, it may change back to the built-in kernel after restarting, so the server should be upgraded carefully
**Note 2**: Although kerl 5.1 supports io uring, io uring cannot get rid of mlock until kernel 5.12; MADV_POPULATE_READ is not supported until kernel 5.14

## 2. Stand-alone deployment

MyTopling can also run on a single machine without using a shared storage model or distributed Compact.

Extract the precompiled tarball:
```bash
sudo tar xf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt
```
This command installs mytopling to /mnt/mynfs/opt, which is just a directory, not a new file system for mount, and mynfs is just a name, not necessarily an NFS file system.

The installed mytopling directory is configured as follows:

Contents | Description
--------------------|----
/mnt/mynfs/opt | Program and dynamic library installation directory, commonly known as PREFIX
/mnt/mynfs/datadir | MyTopling data directory
/mnt/mynfs/log-bin | MyTopling binlog directory
/mnt/mynfs/wal | MyTopling Write-Ahead-Log directory
/mnt/mynfs/infolog | MyTopling infolog directory

## 3. Start mytopling

```bash
# start the script as root user
sudo bash /mnt/mynfs/opt/mytopling-deploy/StandAlone/community/start-mysqld-instance-1.sh
# Enterprise users please use:
# sudo bash /mnt/mynfs/opt/mytopling-deploy/StandAlone/enterprise/start-mysqld-instance-1.sh
```

## 4. Super large transaction problem

The transactions of MyTopling/MyRocks are all executed in memory. For ordinary large transactions, such as large transactions of tens or hundreds of MB, although it is not recommended, there will generally be no problems. However, in order to prevent unexpected OOM, we limit the transaction size to no more than 2GB. This is a soft limit, which can be changed to larger or smaller, but there is still a hard limit of 4GB.

In any case, large transactions, especially those over 1GB, should be avoided as much as possible in business. If it is unavoidable, you can set the mysql variable:

```mysql
set rocksdb_commit_in_the_middle = "on";
```

In this way, instead of completing the entire transaction in memory and then submitting it, it is submitted during the execution of the transaction after accumulating a certain amount of data. This does not conform to the SQL standard, but it solves the problem of MyRocks super large transactions, such as when data is loaded `LOAD DATA INFILE ...`, or super large `INSERT INTO ...`, super large `UPDATE ...`, `DELETE ...` may cause OOM problems.

The disadvantage is that because some data has been committed before the transaction commit, the committed data cannot be rolled back when a rollback is required, and the ACID features of the transaction are lost. Because of this, this parameter is turned off by default.