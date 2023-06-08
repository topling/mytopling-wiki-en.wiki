> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Classic-MySQL-Master-Slave-RHEL8)

This document demonstrates how to deploy a classic MySQL master-slave server based on a precompiled MyTopling.

Enterprise version users can contact customer service to obtain precompiled packages, and community version users can refer to [Compilation Documentation](Build-MyTopling-RHEL8) to compile by themselves.

The demonstration environment of this document uses AlmaLinux 8.6 of the RedHat series to operate on a real machine, and is compatible with Alibaba Cloud Linux 3 and Rocky Linux 8.

## 1. Environmental verification
### 1.1 Check the kernel to ensure that the kernel is above 5.14 so io uring is available

```bash
uname -a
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

### 1.2 Configure domain name resolution on the intranet (private dns can also be used)

```bash
sudo bash -c 'echo "<ip_of_master>" mytopling-instance-1.mytopling.in >> /etc/hosts'
sudo bash -c 'echo "<ip_of_slave>" mytopling-instance-2.mytopling.in >> /etc/hosts'
sudo bash -c 'echo "<ip_of_dcompact>" dcompact.mytopling.in >> /etc/hosts'
```

### 1.3 Make sure that the SSD/NVMe disk (disk1) has enabled Trim (the discard option of mount)

```bash
grep discard /etc/fstab
```

> If the mount does not enable discard, the write operation of the SSD/NVMe disk will be greatly slowed down

### 1.4 Turn off firewall and selinux for the three hosts

```bash
sudo setenforce 0
sudo sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
sudo systemctl disable --now firewalld
```

## 2. Install runtime dependencies and deploy

This chapter (2.x) runs on **two** MyTopling hosts (hosts where the master database and slave database are located) **separately**.

### 2.1 Installation NFS dependencies
```bash
# for powertools, RHEL8 needs to configure the corresponding registry to install gflags
sudo yum install yum-utils -y
sudo yum config-manager --set-enabled powertools
sudo yum install libaio gflags libcurl nfs-utils liburing -y
sudo yum install -y snappy zlib bzip2 lz4
```

### 2.2 Enable NFS sharing

Assume `/disk1` is the formatted and mounted disk,
execute on `mytopling-instance-1`:

```bash
mkdir -p /mnt/mynfs/datadir/mytopling-instance-1
```

execute on `mytopling-instance-2`:

```bash
mkdir -p /mnt/mynfs/datadir/mytopling-instance-2
```

Execute on the two hosts separately:

```bash
echo "/mnt/mynfs *(rw,async,no_root_squash,fsid=1)" >> /etc/exports
# Increase the number of server threads
sudo sed -i  's|#\[nfsd\]|\[nfsd\]|g' /etc/nfs.conf
sudo sed -i  's/# threads=8/threads=64/g' /etc/nfs.conf
sudo systemctl enable --now nfs-server
```

### 2.3 Deploy the MyTopling program

Map the shared disk to the corresponding location, which is the same as the program installation location, or mount the disk to `/mnt/mynfs` by yourself.

```bash
sudo mkdir /mnt/mynfs
# If your disk is not /disk1, replace disk1 with the actual mount location of your nvme disk
# Or you can directly mount the disk to /mnt/mynfs, then you don’t need to add content to fstab
sudo bash -c "echo '/disk1 /mnt/mynfs none defaults,bind 0 0'" >> /etc/fstab
mount -a
```
Install mytopling
```bash
# After running, /mnt/mynfs/opt/ should be the program file of MyTopling
tar xf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt
```

## 3. Initialize dcompact

There is no need to decompress the installation file on the dcompact server, which directly uses the executable file shared by the `instance-1` server.

Execute the following commands in sequence on the dcompact server:

```bash
# Run the following command on the computing server
# Install dependencies
sudo yum install yum-utils -y
sudo yum config-manager --set-enabled powertools
sudo yum install libaio gflags libcurl nfs-utils liburing -y
sudo yum install -y snappy zlib bzip2 lz4
```

Optimize NFS client parameters and mount:

```bash
sudo echo "options sunrpc tcp_slot_table_entries=128" >> /etc/modprobe.d/sunrpc.conf
sudo echo "options sunrpc tcp_max_slot_table_entries=128" >>  /etc/modprobe.d/sunrpc.conf
sudo sysctl -w sunrpc.tcp_slot_table_entries=128
```

Deploy the program and mount NFS:

```bash
sudo mkdir /mnt/mynfs/opt -p
sudo mkdir /mnt/mynfs/datadir/{mytopling-instance-1,mytopling-instance-2} -p
sudo bash -c 'echo "mytopling-instance-1.mytopling.in:/mnt/mynfs/datadir/mytopling-instance-1 /mnt/mynfs/datadir/mytopling-instance-1/ auto rw,nolock,noac,noatime,nofail,_netdev 0 0" >> /etc/fstab'
sudo bash -c 'echo "mytopling-instance-2.mytopling.in:/mnt/mynfs/datadir/mytopling-instance-2 /mnt/mynfs/datadir/mytopling-instance-2/ auto rw,nolock,noac,noatime,nofail,_netdev 0 0" >> /etc/fstab'
# executable program file
sudo bash -c 'echo "mytopling-instance-1.mytopling.in:/mnt/mynfs/opt /mnt/mynfs/opt/ auto ro,nolock,noac,noatime,nofail,_netdev 0 0" >> /etc/fstab'
sudo mount -a
```
```bash
# Start calculation process
sudo bash /mnt/mynfs/opt/mytopling-deploy/Classic-MySQL-Master-Slave-Replication-Dcompact/start-dcompact.sh
```

## 4. Start the database
The required parameters have been set in the startup script, and binlog enables the GITD mode.

Execute on the host mytopling-instance-1.mytopling.in
```bash
sudo bash /mnt/mynfs/opt/mytopling-deploy/Classic-MySQL-Master-Slave-Replication-Dcompact/enterprise/start-mysqld-instance-1.sh
```

Execute on the host mytopling-instance-2.mytopling.in
```bash
sudo bash /mnt/mynfs/opt/mytopling-deploy/Classic-MySQL-Master-Slave-Replication-Dcompact/enterprise/start-mysqld-instance-2.sh
```

Directly execute `/mnt/mynfs/opt/bin/mysql -uroot -S /var/lib/mysql/mysql.sock` to connect

At this point, the two databases are in the initial state, and the master-slave needs to be manually configured, which is the same as the standard MySQL setting mode.

If the slave library has no longer set downstream, you can modify the parameters in the script to close binlog.