### [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Shared-Everything-With-Gluster)

This document demonstrates the use of Gluster to create a three-copy mirrored volume and create a MyTopling shared nothing environment on this volume.  
This chapter can be used as a supplement to [Private Deployment](./Home).

# 1. Runtime environment
The demonstration environment of this document uses AlmaLinux 8.6 of RedHat system to operate on the real machine, which is compatible with Rocky Linux 8. Since CentOS8 has stopped supporting, the dependencies of CentOS7 are too old. AlmaLinux 8 or Rocky Linux 8 is recommended. Not tested on RHEL9 series machines.

Alibaba Cloud Linux has deleted centos-release-gluster. Installing Gluster requires configuring the software source yourself.

# 2. Install Gluster

This section can be used as a prelude to the [private deployment](./Home) environment. After completing this section, you can provide a shared disk mounted to /nfs/mynfs.

## 2.1 Prepare the hardware environment
* Four hosts installed with AlmaLinux 8, intercommunicate within the intranet, and Ethernet interconnection above 10 Gigabit is recommended
* Three of them (mytopling-instance-\[1-3\]) have an SSD mounted to /nvme1 formatted as xfs
* Set the following content for intranet DNS:
```
<mytopling-instance-1's ip>  mytopling-instance-1.mytopling.in
<mytopling-instance-2's ip>  mytopling-instance-2.mytopling.in
<mytopling-instance-3's ip>  mytopling-instance-3.mytopling.in
<dcompact-instance-1's ip>  dcompact-instance-1.mytopling.in
```
If there is no DNS server, add the above content to /etc/hosts of each host

Note: Unless otherwise specified, the three hosts mentioned later in this article specifically refer to `mytopling-instance-1`, `mytopling-instance-2`, and `mytopling-instance-3`

## 2.2 Install Gluster on MyTopling host and configure
Execute on each of the three hosts (mytopling-instance\[1-3\]) to install the Gluster service:
```bash
sudo yum install centos-release-gluster9 -y
# centos-release-gluster referenced an obsolete source and therefore needs to be replaced
sudo sed -i "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# install Gluster
sudo yum install glusterfs-server glusterfs-fuse -y
# start gluster process
sudo systemctl enable glusterd --now
sudo systemctl enable glusterfsd --now
```
After installation, execute on mytopling-instance-1:
```bash
# Only need to execute the following instructions on instance-1
# Note, at this point the ssd on instance-[1-3] should have been mounted under /nvme1, see the previous chapter to prepare the hardware environment
sudo gluster peer probe mytopling-instance-2.mytopling.in
sudo gluster peer probe mytopling-instance-3.mytopling.in
sudo gluster volume create mytopling-volume replica 3 \
         mytopling-instance-1.mytopling.in:/nvme1/gluster \
        mytopling-instance-2.mytopling.in:/nvme1/gluster \
        mytopling-instance-3.mytopling.in:/nvme1/gluster force
sudo gluster volume start mytopling-volume
```
At this point, the newly created Gluster three-copy mirror volume is available. Execute the following commands on the three hosts to mount it to `/mnt/mynfs`:
```bash
# The three hosts execute the following commands
sudo mkdir /mnt/mynfs -p
sudo mount -t glusterfs localhost:/mytopling-volume /mnt/mynfs
```
## 2.3 Install Gluster on the dcompact host and configure
```bash
sudo yum install centos-release-gluster9 -y
# centos-release-gluster referenced an obsolete source and therefore needs to be replaced
sudo sed -i "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sudo sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# 安装 Gluster-fuse
sudo yum install glusterfs-fuse -y
# 挂载共享存储
sudo mkdir /mnt/mynfs -p
sudo mount -t glusterfs mytopling-instance-1.mytopling.in:/mytopling-volume /mnt/mynfs
```
At this point, the operating environment is equivalent to the shared storage operating environment required at the beginning of [Private Deployment](./Home).

# 3. Compile and run MyTopling

See Section 2 of [Private Deployment](./Home) to [clone the code on the compiler host and compile it](Home#2-clone-the-code-on-the-compiler-machine-and-compile). To mount the shared storage on the compilation machine, you can use the commands in the previous section [Install and configure Gluster on the dcompact host](#23-install-gluster-on-the-dcompact-host-and-configure). After execution, MyTopling should be installed under `/mnt/mynfs/opt`.

Note, **do not execute** the **instructions after the second section** in the [Private Deployment](./Home) in the process of executing this article, otherwise the master-slave deployment may fail!

# 4. Configure the runtime environment
Execute separately on **all four hosts** to install dependencies and create database users:
```bash
sudo yum config-manager --set-enabled powertools
sudo yum install libaio liburing gflags libcurl -y
sudo groupadd -g 27 mysql
sudo useradd mysql -u 27 -g 27 --no-create-home -s /sbin/nologin
```
# 5. Start the database
## 5.1 Start dcompact service
run on dcompact-instance-1
```bash
# Start the computing process on the dcompact server
sudo bash /mnt/mynfs/opt/mytopling-scripts/cluster/start-dcompact-instance-1.sh
```
## 5.2 Initialize the main node and start
Execute on mytopling-instance-1 to initialize the database:
```bash
export LD_LIBRARY_PATH=/mnt/mynfs/opt/lib
export ROCKSDB_KICK_OUT_OPTIONS_FILE=1
export TOPLING_SIDEPLUGIN_CONF=/mnt/mynfs/opt/mytopling-scripts/cluster/mytopling-insatnce-1.json
sudo mkdir -p /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
sudo mkdir -p /mnt/mynfs/infolog/mytopling-instance-1/stdlog
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-1
sudo LD_LIBRARY_PATH=$LD_LIBRARY_PATH /mnt/mynfs/opt/bin/mysqld --initialize-insecure --skip-grant-tables \
    --datadir=/mnt/mynfs/datadir/mytopling-instance-1
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,log-bin,wal,infolog}/mytopling-instance-1
```
Before starting the process, it is recommended to check the availability of the dcompact server:
```bash
curl http://dcompact-instance-1.mytopling.in:8000
```
It should return a bunch of HTML strings

Start the MyTopling database service process:
```bash
# Use the root user to start the script and automatically switch to mysql to start the MyTopling process
sudo bash /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-1.sh
```
Or if you don't want to use root to execute the script, you need to explicitly specify the mysql user
```bash
sudo ulimit -n 100000
sudo chmod +x /mnt/mynfs/opt/mytopling-scripts/start-mytopling-instance.sh
su mysql -s /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-1.sh
```
After successful startup, create a synchronization user.
```bash
# Here use sync to use low-complexity passwords, please modify it yourself in the production environment
/mnt/mynfs/opt/bin/mysql -e "CREATE USER IF NOT EXISTS'sync'@'%'IDENTIFIED BY'sync';"
/mnt/mynfs/opt/bin/mysql -e "GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO'sync'@'%'"
/mnt/mynfs/opt/bin/mysql -e "flush privileges"
```
## 4.3 Initialize slave node and start:
Note that during the process of initializing the slave node, do not perform DDL operations on the master library, otherwise the master-slave creation may fail.  
Initialize the first slave node and start:
```bash
sudo mkdir /mnt/mynfs/{datadir,infolog}/mytopling-instance-2 -p
sudo cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-2/ -r
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-2
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,infolog}/mytopling-instance-2
sudo sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-2/auto.cnf
sudo /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-2.sh
```
After starting the slave node, set up the master-slave:
```bash
/mnt/mynfs/opt/bin/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
/mnt/mynfs/opt/bin/mysql -e "start slave"
```
So far, the first slave node (mytopling-instance-2) has been set up, and you can use `/mnt/mynfs/opt/bin/mysql -e "show slave status\G"` to view the running status of the slave node.

Now initialize the second slave (mytopling-instance-3):
```bash
sudo mkdir /mnt/mynfs/{datadir,infolog}/mytopling-instance-3 -p
sudo cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-3/ -r
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-2
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,infolog}/mytopling-instance-3
sudo sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-3/auto.cnf
sudo /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-3.sh
```
After starting the slave node, set up the master-slave:
```bash
/mnt/mynfs/opt/bin/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
/mnt/mynfs/opt/bin/mysql -e "start slave"
```
So far, the second slave node (mytopling-instance-3) is set up.
