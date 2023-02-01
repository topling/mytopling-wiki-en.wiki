### [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/NFS-Quick-Start)

# NFS Quick Start

## 1. Introduction to NFS

NFS has a long history. The earliest version was released in 1984. After decades of development, NFS has long been mature and stable, widely available, and has built-in support on various Unix/Linux. For example, NFS on Linux is a kernel direct Supported file systems, BSD's support for NFS is better than Linux.

NFS is provided in the form of NAS (Network Attached Storage) in many systems. On the public cloud, each cloud vendor has corresponding NAS products, and NFS is one of the basic components in K8s.

This article leads you to configure and enable NFS on Linux (CentOS) in the shortest and fastest way. For more in-depth topics about NFS, you can refer to more professional materials and documents.

## 2. Configure and start NFS Server

First install the necessary packages (most likely already installed on your system):

```bash
sudo yum -y install nfs-utils libnfsidmap
```

Suppose you want to open `/disk1` to other machines through NFS. First, edit `/etc/exports` and add a line in it:

```
/disk1 *(rw,async,no_root_squash,fsid=1)
```

Generally fsid is optional, but if the directory to be opened is /dev/shm, fsid must be specified.

This simplest configuration allows you to quickly build an NFS, ignoring related topics such as security, and you can refer to more professional materials and documents if necessary.

```bash
systemctl start nfs-server
```

## 3. Mount and access NFS on the client machine

First install the necessary packages (most likely already installed on your system):

```bash
sudo yum -y install nfs-utils
```

Mount NFS:

```bash
sudo mkdir /mnt/mynfs # Create this directory to mount NFS
sudo mount -t nfs -o rw,noatime,async nfs-server-ip:/disk1 /mnt/mynfs
```

Now, you can access the `/disk1` directory on the NFS Server through `/mnt/mynfs` on the Client machine