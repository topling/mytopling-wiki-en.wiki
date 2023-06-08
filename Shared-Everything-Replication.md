> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Shared-Everything-Replication)

Referring to this document, users can build a MyTopling master-slave based on `shared-everything` architecture.

There are three servers: MyTopling master, slave, and Dcompact server.

If you don’t need Dcompact, see [here](#4-configuring-master-node-as-stand-alone) and start it after modifying the json file. At this point there are only two servers

The advantage of this architecture is that there is only one copy of data, and the occupied space and compact calculation amount are the same as those of a single database. In contrast, since the database is stored on NFS, data access will incur additional latency.

In addition, the database does not have a multi-copy mechanism at the business level, and data security depends on the storage reliability of the NFS data itself.

## 1. Prerequisites

The operating environment is based on RHEL8 series operating system, with Almalinux 8 test passed.

### 1.1 Pre-configured NFS server

For the configuration method, see [NFS server configuration](NFS-Quick-Start#2-configure-and-start-nfs-server)

The NFS server can be the master node itself, or it can be a separate NFS server.

### 1.2 Configure the number of client connections

See [NFS Client Configuration](NFS-Quick-Start#3-mount-and-access-nfs-on-the-client-machine)

### 1.3 Install runtime dependencies

First check whether the kernel version is above 5.14:
```bash
uname -r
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

Next, install runtime dependencies

```bash
# for powertools, RHEL8 needs to configure the corresponding registry to install gflags
# run the following command on each server to install dependencies
sudo yum install yum-utils -y
sudo yum config-manager --set-enabled powertools
sudo yum install libaio liburing gflags libcurl
```

Running on CentOS7 has not been tested, but the startup script is the same, only the dependent package is slightly different, refer to [this document](Classic-MySQL-Master-Slave-CentOS7) to slightly modify the section of installing dependencies.

### 1.4 DNS resolution

Configure private dns or write to the hosts file of all servers:

```bash
sudo bash -c 'echo "<ip_of_master>" mytopling-instance-1.mytopling.in >> /etc/hosts'
sudo bash -c 'echo "<ip_of_slave>"   mytopling-instance-2.mytopling.in >> /etc/hosts'
sudo bash -c 'echo "<ip_of_dcompact>"         dcompact.mytopling.in >> /etc/hosts'
```

### 1.5 Mount NFS

Execute the following commands on servers other than NFS to mount it:

```bash
NFS_IP="<modified to the IP of the NFS server>"
NFS_EXPORT_POINT="/mnt/mynfs" # Modify according to the configuration of the NFS server
FSTAB_LINE="$NFS_IP:$NFS_EXPORT_POINT /mnt/mynfs auto rw,nolock,noac,noatime,nofail,_netdev 0 0"
sudo bash -c "echo $FSTAB_LINE >> /etc/fstab"
sudo mount -a
```

## 2. Deploy MyTopling installation package

Just decompress once directly on a server with NFS mounted. For the installation package generation method, see [Compile MyTopling](Build-MyTopling-RHEL8)

```bash
sudo tar xf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt
```

## 3. Start the services

Start the Dcompact server
```bash
# Execute on dcompact instance:
sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/start-dcompact.sh
```
Start the master node and execute on the master server:
```bash
sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/community/start-mysqld-instance-1.sh
# Enterprise users use:
# sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/enterprise/start-mysqld-instance-1.sh
# Create a sync user, only required for the first boot
sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/cerate-sync-user.sh
```
Start and initialize the slave node, execute on the slave server:
```bash
sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/community/start-mysqld-instance-2.sh
# Enterprise users use:
# sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/enterprise/start-mysqld-instance-2.sh
# Synchronize from the library, only required after the first creation
sudo bash /mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/init-instance-2.sh
```

## 4. Configuring master node as stand-alone

If you don't want to use distributed compact, you can close it with the following method:

Remove `CFOptions.default.compaction_executor_factory` item in json:
```bash
json="/mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/community/side-plugin-1.sh"
# For enterprise users, please modify it to:
# json="/mnt/mynfs/opt/mytopling-deploy/Shared-Everything-Replication-Dcompact/enterprise/side-plugin-1.sh"
sudo bash sed -i '/compaction_executor_factory/d' $json
```

After modification, start MyTopling as a stand-alone version, no Compact server is required.