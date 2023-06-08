> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/NFS-Quick-Start)

# NFS Quick Start

## 1. Introduction to NFS

NFS has a long history. The earliest version was released in 1984. After decades of development, NFS has long been mature and stable, widely available, and has built-in support on various Unix/Linux. For example, NFS on Linux is a kernel direct supported file systems, BSD's support for NFS is better than Linux.

NFS is provided in the form of NAS (Network Attached Storage) in many systems. On the public cloud, each cloud vendor has corresponding NAS products, and NFS is one of the basic components in K8s.

This article leads you to configure and enable NFS on Linux (RHEL series) in the shortest and fastest way. For more in-depth topics about NFS, you can refer to more professional materials and documents.

## 2. Configure and start NFS Server

First install the necessary packages (most likely already installed on your system):

```bash
sudo yum -y install nfs-utils
```

Suppose you want to open `/disk1` to other machines through NFS. First, edit `/etc/exports` and add a line in it:

```
/disk1 *(rw,async,no_root_squash,fsid=1)
```

Generally fsid is optional, but if the directory to be opened is /dev/shm, fsid must be specified. It is recommended to explicitly specify fsid, which helps to reduce `stale file handle` errors of NFS clients.

Next, increase the number of NFS server threads to improve performance:

For Centos 7/8, find the `/etc/nfs.conf` file to modify the thread number of thread:

```ini
# This line may be commented out, the two should be modified together
[nfsd]
# It is recommended to modify it to 32 or more
threads=64
```

For some releases, there is no `/etc/nfs.conf` but `/etc/sysconfig/nfs`, you can modify the `/etc/sysconfig/nfs` file, and modify the value of `RPCNFSDCOUNT` to be 32 or more.

Next, start the service:

```bash
sudo systemctl enable --now nfs-server
```

This simplest configuration allows you to quickly build an NFS, ignoring related topics such as security, and you can refer to more professional materials and documents if necessary.

## 3. Mount and access NFS on the client machine

First install the necessary packages (most likely already installed on your system):

```bash
sudo yum -y install nfs-utils
```

Increase the number of client connections:

```bash
sudo echo "options sunrpc tcp_slot_table_entries=128" >> /etc/modprobe.d/sunrpc.conf
sudo echo "options sunrpc tcp_max_slot_table_entries=128" >>  /etc/modprobe.d/sunrpc.conf
sudo sysctl -w sunrpc.tcp_slot_table_entries=128
```

Mount NFS:

```bash
sudo mkdir /mnt/mynfs # Create this directory to mount NFS
sudo mount -t nfs -o rw,noatime,async nfs-server-ip:/disk1 /mnt/mynfs
```

Now, you can access the `/disk1` directory on the NFS Server through `/mnt/mynfs` on the client machine.