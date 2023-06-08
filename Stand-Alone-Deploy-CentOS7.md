> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Stand-Alone-Deploy-CentOS7)

This document deploys the stand-alone version of MyTopling running on the CentOS 7 system for enterprise users who cannot upgrade the system.

**Note** The RHEL8 version binary package compiled according to [this document](Build-MyTopling-RHEL8) **cannot** run on CentOS 7.

Compiling the MyTopling binary package of CentOS 7 is complicated, and the documentation is not provided for now. Please contact customer service for enterprise version users to obtain the precompiled package `mytopling-centos7-haswell.tar.gz`.

See [this document](Classic-MySQL-Master-Slave-CentOS7) for the cluster version that supports distributed Compact.

If conditions permit, it is recommended to use a new version of the operating system such as Almalinux 8 / RockyLinux 8.

## 1. Prerequisites

```bash
sudo yum install libaio gflags libcurl
sudo yum install -y snappy zlib bzip2 lz4
```

If the kernel is lower than 5.14, you can use the following command to upgrade:
```bash
sudo yum install elrepo-release -y
# Note that after installing the kernel, modify the default kernel and restart
sudo yum -y --disablerepo="*" --enablerepo="elrepo-kernel" install kernel-ml
```

Or when it is inconvenient to use `elrepo-release` to upgrade, you can use the 5.14 kernel distributed by us:
```bash
sudo yum -y install https://topling-tools.oss-cn-qingdao.aliyuncs.com/kernel-ml-5.14.15-1.el7.elrepo.x86_64.rpm
```

The command to modify the default start-up kernel:
```bash
# View the list of installed kernels
grubby --info=ALL | grep -E "^kernel|^index"
# Modify the default kernel according to the list printed in the previous article, the latest installed kernel is generally 0
grubby --set-default-index=<new_kernel_index>
reboot
```

**Note 1**: Every time `yum update` updates `kernel`, it may change back to the built-in kernel after restarting, so the server should be upgraded carefully.

**Note 2**: Compatibility issues: when CentOS 7 uses the new kernel, **Illegal instruction** errors will occur when running on some CPUs, but it can run normally with the old kernel, but the old kernel has no io uring.

**Note 3**: Although kenerl 5.1 supports io uring, io uring cannot get rid of mlock until kernel 5.12; MADV_POPULATE_READ is not supported until kernel 5.14.

## 2. Stand-alone deployment

MyTopling can also run on a single machine without using a shared storage model or distributed Compact.

Unzip the downloaded tarball:
```bash
sudo tar xzf mytopling-centos7.tar.gz -C /sudo tar xf mytopling-centos7-haswell.tar.gz -C /mnt/mynfs/opt
```
This command installs mytopling to /mnt/mynfs/opt, which is just a directory, not a new file system for mount, and mynfs is just a name, not necessarily an NFS file system. This command installs mytopling to /mnt/mynfs/opt, which is just a directory, not a new file system for mount, where mynfs is just a name, not necessarily an NFS file system.

The installed mytopling directory is configured as follows:
Directories | Description
------------|----
/mnt/mynfs/opt | Program and dynamic library installation directory, commonly known as PREFIX
/mnt/mynfs/datadir | MyTopling data directory
/mnt/mynfs/log-bin | MyTopling binlog directory
/mnt/mynfs/wal | MyTopling Write-Ahead-Log directory
/mnt/mynfs/infolog | MyTopling infolog directory

## 3. Start mytopling

```bash
# Start the script as the root user
sudo bash /mnt/mynfs/opt/mytopling-deploy/StandAlone/enterprise/start-mysqld-instance-1.sh
```

## 4. Super large transaction problem

The transactions of MyTopling/MyRocks are all executed in memory. For ordinary large transactions, such as large transactions of tens or hundreds of MB, although it is not recommended, there will generally be no problems. However, in order to prevent unexpected OOM, we limit the transaction size to no more than 2GB. This is a soft limit, which can be changed to larger or smaller, but there is still a hard limit of 4GB.

In any case, large transactions, especially those over 1GB, should be avoided as much as possible in business. If it is unavoidable, you can set the mysql variable:

```mysql
set rocksdb_commit_in_the_middle = "on";
```

In this way, instead of completing the entire transaction in memory and then submitting it, it is submitted during the execution of the transaction after accumulating a certain amount of data. This does not conform to the SQL standard, but it solves the problem of MyRocks super large transactions, such as when data is loaded `LOAD DATA INFILE ...`, or super large `INSERT INTO ...`, super large `UPDATE ...`, `DELETE ...` may cause OOM problems.

The disadvantage is that because some data has been committed before the transaction commit, the committed data cannot be rolled back when a rollback is required, and the ACID features of the transaction are lost. Because of this, this parameter is turned off by default.