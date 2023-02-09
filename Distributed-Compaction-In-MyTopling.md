> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Distributed-Compaction-In-MyTopling)

# Use Distributed Compaction in MyTopling

## 1. Distributed Compaction
MyTopling is based on [ToplingDB](https://github.com/topling/toplingdb), and [distributed compaction](https://github.com/topling/topling-dcompact) is a killer feature of ToplingDB, so MyTopling naturally obtains all the benefits of distributed compaction.

### 1.1 ToplingZipTable
MyTopling uses the golden combination of ToplingZipTable and Distributed Compaction to transfer compact tasks to dedicated computing nodes and remove the CPU consumption of compact on DB nodes, so DB nodes only have read operations on ToplingZipTable, while The overhead of ToplingZipTable read operations is extremely low, which further reduces the CPU consumption of the DB node.
> Compared with RocksDB BlockBasedTable, ToplingZipTable uses a retrievable memory compression algorithm to perform search and access directly on the compressed data, with lower memory usage and lower CPU overhead for read operations. The corresponding cost is that the overhead of creating ToplingZipTable is high, which is about twice that of BlockBasedTable + zstd. Through distributed compaction, the creation of ToplingZipTable is executed on the compact node without consuming the computing power of the DB node.

### 1.2 Online Services and Compact
According to the traditional method, on the DB node, it not only serves read and write requests, but also executes compact, and the demand characteristics of these two calculations are completely different:
- Serving read and write requests is an online calculation, and the evaluation index is the delay of each request
- Executing Compact is offline calculation, and the evaluation index is the total throughput of all compacts

When these two calculations are executed concurrently, they will compete for resources. Even though online calculations have a higher priority, they will still be dragged down by offline calculations. Therefore, in practical applications, no one dares to run the system load too high. For example, some businesses require that the load of online services should not be higher than 30% during planning, but it may actually be around 10% all year round.

On the other hand, in an LSM engine such as RocksDB, the computing power consumed by the write operation itself does not exceed 10%, while the background thread (Flush & Compact) caused by the write operation consumes the most computing power. The waste is huge, which is actually a waste of money! Distributed Compaction is used to optimize the scheduling and utilization of computing power, improve efficiency and reduce waste:

- Multiple DB nodes can share the same compact server. In this way, because the traffic peaks and troughs of different DBs are staggered in time, on the compact server, the compact requests from different DB nodes will naturally be balanced. The result is improved resource utilization.
- Only compact runs on the compact server, and as an offline calculation, compact is not sensitive to delay. Therefore, we can increase the load on the machine to a high level (for example, 90%, compared to the previous 30%), so as to use another way to improve the utilization of resources
- Compact computing can use idle computing power. On public clouds (such as Alibaba Cloud's preemptible instance, AWS Spot Instance), the price of idle computing power is very cheap, as low as 90% off! From the perspective of users, this reduces the cost of computing resources. From the perspective of public cloud vendors, it improves their resource utilization and creates profits!

## 2. Distributed Compaction based on MySQL traditional master-slave scheme

Based on MySQL's traditional master-slave solution, DB data is generally stored on NVMe SSD. NVMe provides extremely high bandwidth and IOPS, so IO as a system bottleneck has become a thing of the past, and software layer mismatch and CPU have become new bottlenecks.

A long time ago, innodb used asynchronous libaio to improve IO performance. In the past years, this has greatly improved the performance of MySQL, but today, when hardware NVMe and software io uring have become popular, MySQL uses aio. The aio used by MySQL seems a bit powerless. The overhead of the software layer is large, and the hardware performance cannot be fully utilized.

The IO pattern of the LSM-based ToplingDB storage engine is very different from that of InnoDB: only sequential append writing, no random writing. This IO Pattern is very friendly to Flash storage, but on NVMe, the bottleneck is still mainly reflected in the CPU: the CPU consumption of compact. So we use Distributed Compaction.

In the deployment method, the DB node exposes its own data directory to the compact worker node through [[NFS | NFS Quick Start]], so the DB node needs to pay additional NFS service overhead and corresponding network bandwidth. Fortunately, the overhead of NFS service is very low, and the network bandwidth of the data center is also a relatively rich resource (for example, the 8c32g cloud servers of general cloud vendors have a network bandwidth of up to 10Gbps, and the network bandwidth of 16c64g is even as high as 25Gbps).

> Such a high network bandwidth is simply inexhaustible as a MySQL service, and wasting it in vain is a loss of money.

## 3. Distributed Compaction based on MyTopling shared storage scheme

MyTopling supports a master-slave solution based on shared storage. In this solution, the reliability of the underlying shared storage determines the reliability of the entire replica set. Therefore, the storage itself must be reliable and multi-copy (erasure code for DB storage does not apply).

On the public cloud, the most reliable, widely available, and suitable for DB storage are performance-prioritized NAS, such as Alibaba Cloud's Performance NAS products. But compared to NVMe SSD, NAS is far inferior in terms of latency and bandwidth.

But NAS has three huge advantages:
- Pull up a new read-only node in seconds (because the data storage is shared)
- Logically, there is only one copy of data (physically multiple copies), and only one compact is required
- On the public cloud, NAS capacity and IO can be elastically scaled and paid according to actual usage

## 4. Comprehensive comparison

dimension | local NVMe SSD | NAS shared storage | ideal distributed shared storage
-------:|:------------:|:------------:|:------------------:
IOPS    | high (hundreds of thousands) | medium (tens of thousands) | very high (tens of millions)
IO bandwidth | High (several GB/s) | <sup><b>1</b></sup> low (<1GB/s) | very high (hundreds of GB/s)
IO latency | low (<100us) | high (~1ms) | medium (hundreds of us)
durability  | low (hardware broken) | high (11 9's) | high (11 9's)
availability  | medium | medium | high
capacity scalability  | none | high | very high
quickly pull up new nodes | not support | support | support
compact computing consumption | same as copys | only once | only once

<sup><b>1</b></sup> **Note**: The IO bandwidth of cloud vendor NAS is generally the basic `bandwidth + incremental bandwidth`, and the incremental bandwidth increases linearly with the actual data storage capacity of the NAS. For example, the basic bandwidth of Alibaba Cloud's Performance NAS is 600MB/s, and the incremental bandwidth is 0.6MB/s per GiB, that is, for every 1GiB of data volume, the bandwidth increases by 0.6MB/s; the basic bandwidth of other cloud vendors' NAS is generally 100~150MB/s.

The biggest advantage of local NVMe SSD is **low latency**. When there is no ideal distributed shared storage, this advantage is completely unmatched by NAS solutions. However, compared with the shared storage solution, this **low latency** is obtained by using more CPUs (distributed compact calculations). Fortunately, distributed compacts can be executed using **idle computing power**, which greatly alleviates the cost increase caused by this disadvantage.

## 5. Multiple DB instances share dcompact worker

For distributed compact to work normally, the dcompact worker service cannot be interrupted, so there must be at least one dcompact worker node. Even if we only have one DB node, this dcompact worker node is also essential. In this case, distributed compact cannot provide due economic benefits.

Therefore, as a cloud-native DB service, we allow multiple users and multiple DB instances to share the same set of dcompact worker nodes. Through the [Serverless solution](https://github.com/topling/topling-dcompact/blob/main/README.md#3-serverless-distributed-compaction), the dcompact worker cluster can even be automatically elastically scaled, providing sufficient computing power without wasting resources to achieve the highest benefit at the lowest cost.

For private deployment clusters with a certain scale (dozens of nodes can show considerable benefits), whether it is the traditional MySQL master-slave solution based on local NVMe or the new master-slave solution based on shared storage, shared Distributed Compaction can be directly applied:

![image](https://user-images.githubusercontent.com/54310035/217221215-c23775ae-9277-4405-bce7-c18f61ecf9c0.png)