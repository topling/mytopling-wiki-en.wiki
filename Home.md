### [中文版 (Chinese)](https://github.com/topling/mytopling/wiki)

This document is intended to help users complete a MyTopling privatization deployment. Users need to solve the unstable network problem of github connection and the deployment and mounting of shared storage (usually NFS) by themselves ([[NFS 快速入门 | NFS Quick Start]]).

# 1. Compiler Environment

The demonstration environment of this document uses AlmaLinux 8.6 of the RedHat system to operate on a real machine, and is compatible with Alibaba Cloud Linux 3 and Rocky Linux 8. Since CentOS8 has stopped supporting, the dependencies of CentOS7 are too old. AlmaLinux 8 or Rocky Linux 8 is recommended. Not tested on RHEL9 series machines.

First, the three hosts mount NFS to /mnt/mynfs as a shared directory. Installing programs into NFS can greatly simplify the deployment and installation process. The recommended directory structure is:

Directory | explanation
-------------------|----
/mnt/mynfs/opt     | Program and dynamic library installation directory, commonly known as PREFIX
/mnt/mynfs/datadir | MyTopling data directory
/mnt/mynfs/log-bin | MyTopling binlog directory
/mnt/mynfs/wal     | MyTopling Write-Ahead-Log directory
/mnt/mynfs/infolog | MyTopling infolog directory

**Note**: This document assumes that you follow the suggested directory structure above for installation and deployment. If you need to modify these directories, be sure to modify all references to these directories together, including all script fragments in this document and all references to these directories in all files in the `mytopling-scripts` directory.

# 2. clone the code on the compiler machine and compile

It is recommended to use a configuration of 32 cores or above for the compilation host. Under this configuration, the compilation and installation time is about 20 minutes.

Please solve the inaccessibility of github by yourself (for example, through a reliable proxy server or using a cloud server in an overseas region of a cloud vendor).

## 2.1 install dependencies

``` bash
sudo yum config-manager --set-enabled powertools # Some linux distributions do not require this line
sudo yum install -y liburing-devel git gcc-c++ gflags-devel libcurl-devel \
    libaio-devel cmake nfs-utils openssl-devel ncurses-devel libtirpc-devel \
    rpcgen bison libudev-devel
```

Now compile and install, please compile and install ToplingDB and MyTopling in the same directory (such as your HOME directory):

## 2.2 Compile and install ToplingDB

ToplingDB has a good modularization, and each plug-in module is located in different github warehouses. During the compilation process of ToplingDB, Makefile will automatically clone each plug-in module from github. The plug-in module topling-rocks is a private repository of github (ToplingDB Enterprise Edition plug-in module), community users do not have access rights, and an error message will be output, just ignore the error message.

``` bash
git clone https://github.com/topling/toplingdb.git --depth 1
cd toplingdb
git submodule update --init --recursive
ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts # silent git
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make install-shared PREFIX=/mnt/mynfs/opt
```

## 2.3 Compile and install MyTopling

**Note, please execute the following command in the upper directory of ToplingDB**

After `git clone`, the toplingdb directory and mytopling directory should be at the same level.

``` bash
git clone https://github.com/topling/mytopling.git --depth 1
cd mytopling
git submodule update --init --recursive
# build.sh will call cmake to generate compiled files to build-rls directory (Release version)
bash build.sh -DTOPLING_LIB_DIR=/mnt/mynfs/opt/lib \
              -DCMAKE_INSTALL_PREFIX=/mnt/mynfs/opt
# compile code
cd build-rls
make -j`nproc`
sudo make install
# Copy the config file (now you are in the build-rls directory)
sudo cp -r ../mytopling-scripts /mnt/mynfs/opt
```

# 3. Deploy and run

In the previous operation process, both MyTopling and ToplingDB are deployed and installed on shared storage `/mnt/mynfs`, so there is no need to install them on each machine in the cluster。

## 3.1 Start the dcompact_worker process on the dcompact server

dcompact refers to **distributed compaction**. This section briefly introduces the most basic usage. For details, please refer to [dcompact documentation](https://github.com/topling/topling-dcompact/blob/main/README.md)

**NOTE**: The instructions described in this section are executed on the dcompact server

```bash
# Run the following command on the computing server
# install dependencies
sudo yum config-manager --set-enabled powertools
sudo yum install libaio liburing gflags libcurl
# Start computing process
sudo bash /mnt/mynfs/opt/mytopling-scripts/start-dcompact.sh
```

## 3.2 On database server mytopling-instance-1

**Note that this section is executed on the database server**, because the dcompact server is shared by multiple database servers, so the instance name is used to distinguish different database servers (mytopling-instance-1 in this example)

It is currently assumed that each host in the cluster has mounted the shared directory `/mnt/mynfs` and has the correct read and write permissions

```bash
sudo yum config-manager --set-enabled powertools
sudo yum install libaio liburing gflags libcurl
```

### 3.2.1 Create a program running user and deploy local private files (such as log file directory)

If you have permission to topling-rocks github private repository, the ToplingDB dynamic library you compile will contain the enterprise version plug-in module, so in the following steps and mytopling-community.json in the start-mysqld.sh script, you can add it Replace with mytopling-enterprise.json to enable the enterprise addon module.

```bash
# Create a log directory
sudo mkdir -p /mnt/mynfs/infolog/mytopling-instance-1/stdlog
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-1
# Create a MySQL user
sudo groupadd -g 27 mysql
sudo useradd mysql -u 27 -g 27 --no-create-home -s /sbin/nologin
chown mysql:mysql -R /mnt/mynfs/infolog
```

### 3.2.2 Initialize the MyTopling database
```bash
export LD_LIBRARY_PATH=/mnt/mynfs/opt/lib
export ROCKSDB_KICK_OUT_OPTIONS_FILE=1
export TOPLING_SIDEPLUGIN_CONF=/mnt/mynfs/opt/mytopling-scripts/mytopling-community.json
mkdir -p /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
chown mysql:mysql -R /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
/mnt/mynfs/opt/bin/mysqld --initialize-insecure --skip-grant-tables \
    --datadir=/mnt/mynfs/datadir/mytopling-instance-1
chown mysql:mysql -R /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1 # must
```

### 3.2.3 Start the MyTopling database service process
**Note**: first modify `http_workers` in `/mnt/mynfs/opt/mytopling-scripts/mytopling-community.json` to the address of your Distributed Compaction server, otherwise Distributed Compaction will not be activated.

Change http_workers to the address of your Distributed Compact server:
 ```json
"http_workers": [
    "// Change here to the address of the dcompact server",
    "http://10.0.0.1:8000"
],
 ```
After the above modification, start the MyTopling database service process:
```bash
# Use the root user to start the script and automatically switch to mysql to start the MyTopling process
sudo bash /mnt/mynfs/opt/mytopling-scripts/start-mysqld.sh
```

Or if you don't want to use root to execute the script, you need to explicitly specify the mysql user

```bash
sudo ulimit -n 100000
chmod +x /mnt/mynfs/opt/mytopling-scripts/start-mysqld.sh
su mysql -s /mnt/mynfs/opt/mytopling-scripts/start-mysqld.sh
```

### Use mysql client to connect to MyTopling
```bash
# Connecting to MyTopling, on the MyTopling database server, local connection
/mnt/mynfs/opt/bin/mysql
```

# 4. other information
## 4.1 About master-slave synchronization

* After modifying the GTID mode related options and server-id in the startup script, MyTopling can be directly used as a slave library, which behaves the same as the classic MySQL master-slave synchronization
* If you use MyTopling as the master library and standard MySQL as the slave library, you need to delete `--binlog-ddl-only=ON` in the startup options. Note: Modifying this option will increase the binlog size, and the increased binlog size will be the same as the classic MySQL binlog size.
* MyTopling **supports the cluster solution of shared-storage architecture**. At this time, all DB nodes share the same data, which avoids binlog replication in MySQL classic master-slave synchronization. Refer to [Configuring Gluster-based master-slave](./Shared-Everything-With-Gluster).

## 4.2 Elastic Scaling of Computing Clusters
The dcompact cluster supports elastic scaling of computing nodes and dynamic mounting of NAS, but it needs to configure the nginx forwarding server and modify related options. The corresponding documents are being written

* Prometheus + Grafana related indicator monitoring
  * MyTopling provides a ToplingDB engine-level Prometheus monitoring interface, and users can [configure monitoring by themselves](https://github.com/topling/sideplugin-wiki-en/wiki)
  * For other monitoring at the MySQL level, configure MyTopling according to MySQL
* Engine web monitoring
  * Configuring according to this document, users can visit `http://mysql-instance-1-host:8000` to view engine monitoring. [related documents](https://github.com/topling/sideplugin-wiki-en/wiki/WebView)
  * [Operating Instructions for the Web Interface](https://topling.cn/todis-monitor)
* Operations after connecting for the first time
  * After MySQL is initialized, by default, only the root account can be used to connect locally, and users need to create their own users for other users to connect. Please check the official MySQL documentation for related matters.
