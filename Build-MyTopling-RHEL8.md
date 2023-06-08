> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Build-MyTopling-RHEL8)

This document demonstrates how to build MyTopling on the RHEL8 series operating system. Users need to solve the network problem of unstable github connection by themselves.

# 1. Build environment

The demonstration environment of this document uses AlmaLinux 8.6 of the RedHat series to operate on a real machine, and is compatible with Alibaba Cloud Linux 3 and Rocky Linux 8. Since CentOS 8 has stopped supporting and the dependencies of CentOS 7 are too old, AlmaLinux 8 or Rocky Linux 8 is recommended. Not tested on RHEL9 series machines.

First, the three hosts mount NFS to /mnt/mynfs as a shared directory. Installing programs into NFS can greatly simplify the deployment and installation process. The recommended directory structure is:

Directory | explanation
-------------------|----
/mnt/mynfs/opt     | Program and dynamic library installation directory, commonly known as PREFIX
/mnt/mynfs/datadir | MyTopling data directory
/mnt/mynfs/log-bin | MyTopling binlog directory
/mnt/mynfs/wal     | MyTopling Write-Ahead-Log directory
/mnt/mynfs/infolog | MyTopling infolog directory

**Note**: This document assumes that you follow the suggested directory structure above for installation and deployment. If you need to modify these directories, be sure to modify all references to these directories together, including all script fragments in this document and all references to these directories in all files in the `mytopling-deploy` directory.

# 2. Clone the code on the compiler machine and build

In order to save users' time, we have prepared a one-click script to assist users in building MyTopling. You can use the following commands to compile and package MyTopling:

```bash
git clone https://github.com/topling/mytopling-deploy.git --depth 1
sudo UPDATE_KERNEL_HEADERS=1 bash mytopling-deploy/build/one-key-build-on-rhel8.sh
```

After the compilation is complete, you can use the following command to package:

```bash
tar czf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt .
```

It is recommended to use a configuration of 32 cores or above for the compiler machine. Under this configuration, the compilation and installation takes about 20 minutes.

Please solve the inaccessibility of github by yourself (for example, through a reliable proxy server or using a cloud server in an overseas region of a cloud vendor).

## 2.1 Install dependencies

Check if a newer version of the kernel headers is installed (version≥5.14):
```bash
rpm -qa kernel-* | grep headers | grep -E "headers-(5\.([4-9]|[1-9][0-9]+)|[6-9]\.)"
```

An output means that it has been installed, otherwise you can install a higher version of the kernel header file to ensure that the output binary supports io uring:
```bash
sudo yum install elrepo-release -y;
sudo yum -y --disablerepo="*" --enablerepo="elrepo-kernel" install kernel-ml-headers --allowerasing
```

Install and build dependencies:
``` bash
sudo yum install yum-utils -y
# for powertools, RHEL8 needs to configure the corresponding registry to install gflags
sudo yum config-manager --set-enabled powertools
sudo yum install -y liburing-devel git gcc-c++ gflags-devel libcurl-devel \
    snappy-devel zlib-devel bzip2-devel lz4-devel \
    libaio-devel cmake nfs-utils openssl-devel ncurses-devel libtirpc-devel \
    rpcgen bison libudev-devel
```

Now compile and install. Please compile and install ToplingDB and MyTopling in the same directory (such as your HOME directory):

## 2.2 Compile and install ToplingDB

ToplingDB has a good modularization, and each plugin module is located in different github repositories. During the compilation process of ToplingDB, Makefile will automatically clone each plugin module from github. The plugin module topling-rocks is a private repository on github (ToplingDB Enterprise Edition plugin module), which community users do not have access to, and an error message will be output. Just ignore the error message.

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
sudo git clone https://github.com/topling/mytopling-deploy.git /mnt/mynfs/opt/mytopling --depth 1
```

After the compilation is complete, you can use the following command to package:
```bash
tar czf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt .
```


# 3. Other information
## 3.1 About master-slave replication
MyTopling supports the cluster solution of **Shared Storage** architecture. At this time, all DB nodes share the same data, which avoids binlog replication in MySQL classic master-slave replication. Refer to [Configuring Gluster-based master-slave] (Shared-Everything- With-Gluster). In this example, the startup parameter `--binlog-ddl-only=ON` in start-mysqld.sh is used for this purpose, indicating that when the node is used as the master library, the generated binlog only contains ddl operations. The slave database based on shared storage only needs to maintain the same data dictionary as the master database, and the underlying ToplingDB storage engine will maintain data consistency with the master database. Such a slave library can pull up new nodes in seconds and start serving read-only queries immediately.

* After modifying the GTID mode related options and server-id in the startup script, MyTopling can be directly used as a slave, which behaves the same as the classic MySQL master-slave replication
* If you use MyTopling as the master and standard MySQL as the slave, you need to delete `--binlog-ddl-only=ON` in the startup options. Note: Modifying this option will increase the binlog size, and the increased binlog size will be the same as the classic MySQL binlog size.


## 4.2 Elastic Scaling of Computing Clusters
The dcompact cluster supports elastic scaling of computing nodes and dynamic mounting of NAS, but you need to configure the nginx forwarding server and modify related options. The corresponding documents are being written

* Prometheus + Grafana, related metrics monitoring
  * MyTopling provides a ToplingDB-engine-level Prometheus monitoring interface, and users can [configure monitoring by themselves](https://github.com/topling/sideplugin-wiki-en/wiki)
  * For other monitoring at the MySQL level, configure MyTopling according to MySQL
* Engine monitoring on web
  * Configuring according to this document, users can visit `http://mysql-instance-1-host:8000` to view engine monitoring. [related documents](https://github.com/topling/sideplugin-wiki-en/wiki/WebView)
  * [Operating Instructions for the Web Interface](https://topling.cn/todis-monitor)
* Operations after connecting for the first time
  * After MySQL is initialized, by default, only the root account can be used to connect locally, and you need to create their own users for others to connect. Please check the official MySQL documentation for related matters.
