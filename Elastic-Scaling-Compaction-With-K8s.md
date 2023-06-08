> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Elastic-Scaling-Compaction-With-K8s)

This document demonstrates how to use k8s to implement elastic scaling of remote Compaction clusters.

## 1. Prerequisites

1. Deployed k8s

2. Predefined private dns or written hosts

```bash
<ip_of_private_mirror_source> registry.mytopling.in
<ip_of_node01> node01.mytopling.in
<ip_of_node02> node02.mytopling.in
<ip_of_instance-1> mytopling-instance-1.mytopling.in
<ip_of_instance-2> mytopling-instance-2.mytopling.in
```

The actual number of k8s nodes should be at least 2 to ensure high availability of the dcompact service.
As long as one of node1 and node2 is online, requests for dcompact are sent in turn to the active dcompact containers on each node.

## 2. Import private image

Community Edition users can import images on registry.mytopling.in using the following command:

```bash
docker pull registry.cn-guangzhou.aliyuncs.com/topling/dcompact-community:v0.0.1
docker tag registry.cn-guangzhou.aliyuncs.com/topling/dcompact-community:v0.0.1 registry.mytopling.in:5000/topling/dcompact-community:v0.0.1
docker pull registry.cn-guangzhou.aliyuncs.com/topling/nginx-labour:v0.0.1
docker tag registry.cn-guangzhou.aliyuncs.com/topling/nginx-labour:v0.0.1 registry.mytopling.in:5000/topling/nginx-labour:v0.0.1
```

Enterprise users can import images on registry.mytopling.in as follows:

```bash
# download
docker load < dcompact-enterprise.tar.gz # Contact customer service to obtain dcompact-enterprise.tar.gz
docker tag dcompact-enterprise:v0.0.1 registry.mytopling.in:5000/topling/dcompact-enterprise:v0.0.1
docker pull registry.cn-guangzhou.aliyuncs.com/topling/nginx-labour:v0.0.1
docker tag registry.cn-guangzhou.aliyuncs.com/topling/nginx-labour:v0.0.1 registry.mytopling.in:5000/topling/nginx-labour:v0.0.1
```

## 3. Start the dcompact service

### 3.1 Test the registry service of the local k8s node
Execute on each node
```bash
curl registry.mytopling.in:5000/v2/_catalog
```

Test whether the local registry has been configured successfully.

If you get something like
```
{"repositories":["topling/dcompact-community","topling/forward-nginx"]}
```
it indicates that the configuration is successful.

If you get
```
Error response from daemon: Get "https://10.6.0.13:5000/v2/": http: server gave HTTP response to HTTPS client
```
it indicates that the local registry is not configured.
At this point you should modify `/etc/docker/daemon.json`
```json
// The content should look like
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "insecure-registries": ["registry.mytopling.in:5000"],
  "registry-mirrors": ["https://ud6340vz.mirror.aliyuncs.com"]
}
```
Add `"insecure-registries": ["registry.mytopling.in:5000"],` to the first level according to the above format.

### 3.2 Start dcompact service

Execute on the k8s control node

```bash
kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/dcompact-community.yaml
# For enterprise users
# kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/dcompact-enterprise.yaml
```

to start the service.

## 4. View performance monitoring

```bash
kubectl get hpa
```
should print something like:
```
NAME           REFERENCE                        TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
dcompact-hpa   Deployment/dcompact-deployment  3%/80%   2         10        2          38m
```
It indicates that the service started normally.

If the word `<unknown>` appears in TARGETS, it may be that monitoring is not installed. HA-related services can be installed using `kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/metrics-server-components.yaml`.

We can see that the maximum value of the dcompact container is 10, you can adjust the elastic scaling part configuration in `mytopling-depoly/Elastic-Dcompact/k8s/dcompact-community.yaml`:
```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: dcompact-hpa
  labels:
    app: dcompact
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: dcompact-deployment
  minReplicas: 2 # Minimum number of Nodes
  maxReplicas: 10 # Maximum Number of Nodes
  targetCPUUtilizationPercentage: 80 # target cpu usage (in percent)
```

## 5. Adjust the resource usage of a single POD:
See `dcompact-*.yaml` used.
Modify the configuration in the container:

```yaml
        resources:
          limits:
            cpu: 16
            memory: 32G
```

In the above configuration, each POD is limited to 16 cores and 32G memory. If your node instance has less than 16 cores, the dcompact service cannot be started. At this time, the configuration quantity should be modified according to the number of physical machine cores.

## 6. Start the server

This chapter (6.x) runs on **two** MyTopling hosts (hosts where the master database and slave database are located) **separately**

### 6.1 Check the kernel to ensure that the kernel is above 5.14 so io uring is available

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

### 6.2 Make sure that the SSD/NVMe disk (disk1) has enabled Trim (the discard option of mount)

```bash
grep discard /etc/fstab
```

> If the mount does not enable discard, the write operation of the SSD/NVMe disk will be greatly slowed down

### 6.3 Turn off firewall and selinux for the two hosts

```bash
sudo setenforce 0
sudo sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
sudo systemctl disable --now firewalld
```

### 6.4 Installation NFS dependencies
```bash
# for powertools, RHEL8 needs to configure the corresponding registry to install gflags
sudo yum install yum-utils -y
sudo yum config-manager --set-enabled powertools
sudo yum install libaio gflags libcurl nfs-utils liburing -y
sudo yum install -y snappy zlib bzip2 lz4
```

### 6.5 Enable NFS sharing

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

### 6.6 Deploy the MyTopling program

Map the shared disk to the corresponding location, which is the same as the program installation location, or mount the disk to `/mnt/mynfs` by yourself.

```bash
sudo mkdir /mnt/mynfs
# If your disk is not /disk1, replace disk1 with the actual mount location of your nvme disk
# Or you can directly mount the disk to /mnt/mynfs, then you don’t need to add content to fstab
sudo bash -c "echo '/disk1 /mnt/mynfs none defaults,bind 0 0'" >> /etc/fstab
mount -a
```

For `mytopling-rhel8-haswell.tar.gz` file, the community version can be [compiled by yourself](./Buld-MyTopling-RLEL8), and then install mytopling
```bash
# After running, /mnt/mynfs/opt/ should be the program file of MyTopling
tar xf mytopling-rhel8-haswell.tar.gz -C /mnt/mynfs/opt
```

### 6.7 Start the database

Here is the MyTopling master-slave configuration when using auto scaling.
Use the following command to start two databases:

```bash
sudo bash /mnt/mynfs/opt/mytopling-depoly/Elastic-Dcompact/community/start-mytopling-instance-1.sh
sudo bash /mnt/mynfs/opt/mytopling-depoly/Elastic-Dcompact/community/start-mytopling-instance-2.sh
# For enterprise users
# sudo bash mytopling-depoly/Elastic-Dcompact/enterprise/start-mytopling-instance-1.sh
# sudo bash mytopling-depoly/Elastic-Dcompact/enterprise/start-mytopling-instance-2.sh
```

Note that both mytopling-instance-1 and mytopling-instance-2 servers use the dcompact service, so the dcompact server in their above configuration can provide services to more MyTopling instances, and pay attention to ensure that the insatnce-name in the json configuration file of each MyTopling instance is **globally unique across clusters using the same dcompact**.