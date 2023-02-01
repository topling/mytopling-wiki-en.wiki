### [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Distributed-Compaction-In-MyTopling)

MyTopling is MySQL based on [ToplingDB](https://github.com/topling/toplingdb), forked from MyRocks, and ToplingDB is forked from RocksDB, compatible with the RocksDB interface, so that MyTopling can reuse most of the results of MyRocks.

At present, MyTopling is provided to users through cloud-native DBaaS. For this purpose, we have produced a [video tutorial](https://www.zhihu.com/zvideo/1555988873901264896) to help users get started quickly. Users can also [[compile, install, and deploy | Home]] from source code by themselves.

## (1) sysbench introduction
[sysbench](https://github.com/akopytov/sysbench) is a modular, cross-platform, multi-threaded benchmarking tool, which is mainly used to evaluate and test the database load under various system parameters. It mainly includes the following tests:
* CPU performance, disk IO performance
* Scheduler performance, POSIX thread performance
* Memory allocation and transfer speed
* Database Performance (OLTP Benchmarks)

The database OLTP test of sysbench supports MySQL, PostgreSQL, and Oracle. It is mainly used for Linux operating systems at present. The open source community has ported sysbench to Windows and supports the benchmark test of SQL Server.  
So, we benchmark MyTopling with sysbench and compare it against the mainstream MySQL variants (vanilla MySQL, MyRocks, PolarDB). Because the original sysbench has some deficiencies, we forked it and made a [modified version](https://github.com/topling/sysbench). The main modifications are as follows:

### 1.1. Random Data vs. Real Data
For non-indexed string columns, the original sysbench is filled with randomly generated data, which is very convenient for quickly finding out the SQL performance, but randomly generated data cannot simulate real scenarios in the business. Therefore, we have added the function of loading real data from files to sysbench (newly added --use-file and --filename command-line options), so that real business data can be used for testing.

### 1.2. Random number distribution of index field
Random and real data are for non-indexed string fields.  
For index fields, sysbench uses integers, and specifies its random number distribution through --randtype=XXXX. By default, the random number distribution is special. The test is a scene with a large amount of hot data. To test a scene with a uniform distribution, The random number distribution --randtype=uniform needs to be explicitly specified. We used the --randtype=uniform option in both tests (required for real data testing as well).

### 1.3. Retrieve rows from a table and Covering Index
When searching through the secondary index, if you only get the fields of the secondary index and the primary key field, you only need to access the secondary index itself, and do not need to access the contents of other fields. This is called Covering Index.

#### 1.3.1. select_random_ranges
The select_random_ranges test of sysbench hits the Covering Index:
```mysql
SELECT count(k) FROM sbtest1 WHERE k BETWEEN ? AND ? OR ...
```
This leads to the result of select_random_ranges not having much reference value, so we added a --secondary_ranges command line option, whose default value is 1, to indicate whether to retrieve rows from a table when searching through the secondary index. It made a small modification to the original SQL statement, and let MySQL retrieve rows from a table by accessing the non-indexed field c:

```mysql
SELECT sum(length(c)) FROM sbtest1 WHERE k BETWEEN ? AND ? OR ...
```
#### 1.3.2. oltp_read_only and oltp_read_write
In oltp_read_only and oltp_read_write, when --secondary_ranges=1, a new test will be added:
```mysql
SELECT length(c) FROM sbtest{idx} WHERE k >= {rand} LIMIT {range_size}
-- The test searches the non-indexed field c through the secondary index, forcing retrieving rows from a table.
```
For MySQL/MyTopling/PolarDB, MRR (Multi-Range Read) will be used when retrieving rows from a table from the secondary index, and MyTopling has [deeply optimized](https://zhuanlan.zhihu.com/p/557592321) this.  
For select_random_ranges, if it does not retrieve rows from a table (secondary_ranges=0), it will hit the Covering Index, and the test result is dozens of times higher than when retrieving rows from a table.

### 1.4. Network Bandwidth
对于回表查询，返回字符串列的内容，需要消耗很大的网络带宽，例如对 wikipedia 数据，单条数据平均长度 2.8K，很容易就会把网络带宽打满。我们在测试中就遇到了这个问题：在 select_random_points 测试中，MyTopling 远远超出了网络基础带宽，突发带宽持续一会儿，就被云平台限速了。
所以，我们需要修改 sysbench 的 select 语句，既让它访问字符串列引发回表，但又避免消耗巨大的网络带宽，将以下语句：
For queries that retrieves rows from a table, returning the contents of string columns consumes a lot of network bandwidth. For example, for wikipedia data, the average length of a single piece of data is 2.8K, which can easily fill up the network bandwidth. We encountered this problem in the test: in the select_random_points test, MyTopling far exceeded the basic network bandwidth, and the burst bandwidth lasted for a while, and was limited by the cloud platform. Therefore, we need to modify the select statement of sysbench, let it access the string column and trigger retrieving rows from a table, but avoid consuming huge network bandwidth, change the following statement
```mysql
SELECT id, k, c, pad FROM sbtest1 WHERE k IN (...)
```
to (See [this commit](https://github.com/topling/sysbench/commit/e9ea09fd064fb46070b9dd6fee74e86183f71ac1) for details)：
```mysql
SELECT id, k, length(c), length(pad) FROM sbtest1 WHERE k IN (...)
```
## (2) Software and hardware specifications
We use 8c32g specifications (MySQL 8.0) for PolarDB. The specific CPU model and frequency are unknown, and the MySQL client only connects to the primary node.  
MyTopling and other MySQL distributions use ECS cloud server, which is also 8c32g, and the database storage uses performance NAS or local SSD. The advantage of NAS is that the capacity is almost unlimited, and the bandwidth can scale linearly with the capacity on top of the basic bandwidth.

storage | ECS specification (8c32g) | CPU model | CPU base frequency | CPU turbo | network PPS | network bandwidth | Comprehensive performance
-----|-----------------|---------|----------|---------|----------|---------|---------
performance NAS | [ecs.g7.2xlarge](https://help.aliyun.com/document_detail/25378.html#g7) | Xeon 8369B | 2.7G | 3.5G | 1.6 million | 5G~10G | slightly stronger
local SSD | [ecs.i3g.2xlarge](https://help.aliyun.com/document_detail/25378.html#i3g) | Xeon 8269CY | 2.5G | 3.2G | 1.75 million | 3G~10G | slightly weaker

Because PolarDB does not have a binlog, all other MySQLs also close the binlog, but InnoDB's Redo Log and ToplingDB/RocksDB's WAL Log are both open, and both innodb_flush_log_at_trx_commit and rocksdb_flush_log_at_trx_commit are 2 (disk flushing per second).

The version of MyTopling used in the test is topling-8.0.28, forked from the myrocks-8.0.28 used in the test.

The original MySQL version installed using yum: 8.0.26. Key configuration items:

key configuration  | MyTopling | MyRocks | PolarDB | Original MySQL
-----------|-----------|---------|---------|-----------
release form  | compile by self  | compile by self | cloud DB service | yum install
MySQL 版本 | 8.0.28 |8.0.28 | 8.0.1.1.29.1 | 8.0.26
binlog	   | off    | off | off | off
flush_log_at_trx_commit	| 2 | 2 | 1 | 2
block cache size <br/>buffer_pool_size | NA | 24G | 24G | 24G
MemTable | Topling CSPP | SkipList | NA | NA
SST      | Topling Table | BlockBasedTable | NA | NA
Compact  | distributed	| local | NA | NA

## (3) Data volume
Some sysbench tests require that the number of tables must be 1.  
For the sake of uniformity, we set the number of tables to 1 for all tests. For random data and file data, we tested:

  Data Sources  | number of tables | number of rows | data size | average per line
-------------|------------|-----------|---------|---------
randomly generated data  | 1 | 200 million  | 40 G  | ~ 200 B
wikipedia file | 1 | 38 million  | 109 G  | ~ 2.8 KB

## (4) Test results
It can be seen that PolarDB is indeed well-deserved, and its comprehensive performance is much higher than that of the original MySQL and MyRocks.

MyTopling benefits from a series of advanced technologies such as distributed Compact and searchable memory compression, and is far ahead of the original MySQL and MyRocks in terms of performance and storage space. Compared with PolarDB, MyTopling still has many advantages:

1. Save 4~5 times storage space
1. Write performance is significantly ahead of PolarDB
1. read performance
   - MyTopling lags behind PolarDB for covering index queries
   - When using NAS, because the storage bandwidth and latency are much worse than PolarDB, MyTopling only leads some indicators
   - When using local SSD, MyTopling leads PolarDB in all metrics except covering index

### 4.1. wikipedia real data
In the wikipdia test, we added a **PolarDB-C**, which means that PolarDB enables `ROW_FORMAT=COMPRESSED`, and the other parameters are exactly the same.

#### 4.1.1. phases of testing
We divided the entire test into multiple stages: prepare, read, compact, read, write, read.

#### 4.1.2. database space usage
uncompacted | Space occupied after prepare and before compact
------------|-----------------------------------
compacted | space occupied after compact amd before write

![image](https://user-images.githubusercontent.com/1574991/210159906-79d77f3c-51ff-4937-bb82-0ec509968ce4.png)

**Note 1**: The space occupied after the write test is not shown in the figure, because the write speed of each DB is different, but the test time is the same, resulting in a different amount of written data, and the total space occupied is not comparable.  
**Note 2**: PolarDB and the original version of MySQL (InnoDB) do not have Compact (optimize table is not recommended in practice), and the figure shows that uncompacted and compacted have the same size.

#### 4.1.3. prepare data
We use auto_increment primary key and divide prepare into two phases: **insert data** and **create index**. In this way, we can measure the time consumption of each stage separately.

![image](https://user-images.githubusercontent.com/1574991/210159925-1f70e984-be82-4d58-95ae-a1e3f575676b.png)


It can be seen that in the insert phase, MyTopling running on NAS is the fastest, faster than running on local SSD, because NAS is more friendly to distributed compact, MyTopling is only a little faster than MyRocks, because sysbench inserts every There is only one thread for each table, which cannot take advantage of MyTopling's multithreading.

When creating index, MyTopling running on the local SSD is faster, because create index scans the entire table from beginning to end, and after prepare, the amount of data exceeds the memory size, and re-scan (single thread) from beginning to end, which happens to be cached every time No hit, so the bottleneck is on (single-thread) storage bandwidth, and the local SSD is dominant. The performance of MyTopling SSD is only a little more than twice that of MyRocks. This is because although the performance of the key steps of create index in MyTopling has been improved by 20 to 30 times, the synthesis time is dragged down by other steps.

#### 4.1.4. test topics
The tests in sysbench include single tests and mixed tests. Our read test only compares single tests, and the number of threads in the test is 32.

##### (1). write(update & insert)
write is divided into two test items, oltp_write_only and oltp_insert, oltp_write_only is a mixed test, and oltp_insert is a single test, which is simply inserted.
```mysql
-- The oltp_write_only hybrid test has four statements:
 UPDATE sbtest1 SET k=k+1 WHERE id=? -- 1: index_updates has a secondary index on the updated column
 UPDATE sbtest1 SET c=? WHERE id=?   -- 2: non_index_updates has no secondary indexes on updated columns
 DELETE FROM sbtest1 WHERE id=?      -- 3: delete
 INSERT INTO sbtest1 (id, k, c, pad) -- 4: insert, the oltp_insert single test contains only this statement
              VALUES (?, ?, ?, ?)  
```
![image](https://user-images.githubusercontent.com/1574991/210159949-1cf838d1-1940-4c05-9b14-e0f9a732e339.png)

Because it is multi-threaded writing, MyTopling's multi-threaded transaction processing capabilities are fully demonstrated (compared to single-threaded writing in the prepare phase), oltp_write_only because it contains update, and update needs to be read (and will hit a certain data), so MyTopling NAS because Due to IO reasons, the performance index is much lower. oltp_insert also reads (unique_check), but doesn't hit any data.  
The write performance of each database is different, but the execution time of the test items is the same, so the amount of newly written data varies greatly:

![image](https://user-images.githubusercontent.com/1574991/210159979-1fd6b577-e343-4cc5-a763-54b340025c6c.png)

In fact, the amount of updated data is also very different, but it is not reflected in this figure, because `select max(id) - {prepared_row}` is used.

##### (2). oltp_point_select
oltp_point_select is the simplest test: `SELECT length(c) FROM sbtest1 WHERE id = ?`

Three sets of histograms represent the reads in the three phases, respectively.

![image](https://user-images.githubusercontent.com/1574991/210160011-4c57af71-7cb0-4f01-b81a-bad905e81daf.png)

Thanks to the retrievable memory compression algorithm, MyTopling occupies less space and has a high cache hit rate, so its performance is comparable to that of PolarDB (without compression), especially after MyTopling NAS compact, which is much higher than PolarDB and also faster than MyTopling SSD. High, because at this time all the data can be put into the memory, and the CPU of MyTopling NAS is stronger than that of MyTopling SSD.  
Although PolarDB-C saves about half of the storage space compared to PolarDB (it is still much larger than MyTopling, refer to the previous space usage comparison), but the performance drops a lot.

##### (3). select_random_points=100
This query statement is: `SELECT id, k, length(c), length(pad) FROM sbtest1 WHERE k IN (...)`.  
This statement not only executes the table return operation through the secondary index, but also avoids Consumes too much network bandwidth. This query statement will use MySQL's MRR (Multi Range Read), and MyTopling has deeply optimized this using io_uring through MultiGet, with the best performance.
![image](https://user-images.githubusercontent.com/1574991/210160021-37771423-63d9-4632-ad59-6aa6d9d63375.png)

The performance of MyTopling NAS after write is not good enough because it has reached the upper limit of IOPS of NAS (30,000). Since each statement accesses 100 pieces of data on average, this TPS must be multiplied by 100 to obtain the equivalent QPS.

##### (4). select_random_ranges retrieves 100 rows from a table
The query statement is:
```mywql
SELECT count(*), sum(length(c)) FROM sbtest1 WHERE id IN
(SELECT * FROM (SELECT id FROM sbtest1 WHERE k BETWEEN ? AND ? [OR ...] LIMIT 100) as t)
```
This statement is relatively complicated, but it is still very simple to disassemble. It is to select some ids in multiple ranges through the secondary index k, and then use these ids to return to retrieve rows from a table. This query will also use MRR.
![image](https://user-images.githubusercontent.com/1574991/210160120-901e087f-30ad-4860-8cfa-329212e70533.png)

The overall indicator results are similar to select_random_points=100 for similar reasons.

##### (5). select_random_ranges does not retrieve rows from a table
The query statement is: `SELECT count(k) FROM sbtest1 WHERE k BETWEEN ? AND ? OR [ ... ]`  
The select_random_ranges of the original sysbench only supports this statement. This query will use the Covering Index instead of returning to the table, so it will all be operated in memory, reflecting the performance of the CPU and the optimization of the code. PolarDB has obvious advantages in this test, and it is faster than MyTopling. few.
![image](https://user-images.githubusercontent.com/1574991/210160126-92629ec7-7618-4895-8fcc-de0e6785df7f.png)

The performance of after write MyTopling drops significantly because MyTopling writes the fastest and writes the most data. The negative impact of LSM read amplification is fully reflected.

#### 4.1.4. conclusion
By embracing cloud native, MyTopling optimizes performance and cost (storage + computing) at the same time, achieving the purpose of elastic scaling, cost reduction and efficiency increase.

### 4.2. randomly generated data
Test on randomly generated data, no PolarDB-C (ROW_FORMAT=COMPRESSED) and the following differences:：

MyTopling NAS | acceptCompressionRatio=0.55
--------------|-----------------------------
MyTopling SSD | acceptCompressionRatio=0.80

When the compressed data is XX times larger than the uncompressed data, the compression is abandoned. This is because the more difficult to compress the data, the more CPU will be consumed for compression and decompression, and at the same time, the gain in storage space will be less. This is a double disadvantage. Randomly generated data is difficult to compress (some real business data is also difficult to compress), which is a huge waste, so acceptCompressionRatio is a threshold to delineate the boundary between "easy to compress" and "difficult to compress".

The data randomly generated by sysbench has a compression ratio between 0.6 and 0.7. In this way, MyTopling NAS needs to decompress during the read test, while MyTopling SSD reads the original data without decompression.

Other indicator characteristics and the principles behind them are similar to the wikipedia test results:

#### 4.2.1. database space usage
![image](https://user-images.githubusercontent.com/1574991/210160186-49308913-7692-40c6-a4a1-064a7b0ca6c2.png)

#### 4.2.2. prepare data
![image](https://user-images.githubusercontent.com/1574991/210160192-7e0e6d07-f181-494e-ba1f-88ea0caf528f.png)

For MyTopling NAS and MyTopling SSD, the difference in the create index stage is partly whether the data is compressed or not, and partly is the network bandwidth.

#### 4.2.3. test topics
##### (1). write(update & insert)
![image](https://user-images.githubusercontent.com/1574991/210160197-4d28eafc-a1bc-4bd5-98fc-65285061a664.png)
![image](https://user-images.githubusercontent.com/1574991/210160201-590d1c87-9d7e-4400-aa83-080d2c63bdb6.png)


##### (2). oltp_point_select
![image](https://user-images.githubusercontent.com/1574991/210160207-972aece5-9d71-4f68-a672-5fbd49b8a48d.png)

##### (3). select_random_points=100
![image](https://user-images.githubusercontent.com/1574991/210160218-be864e28-2d52-49b4-a454-dbb71072e783.png)

It can be seen from this figure that even in the case of poor compression ratio, the Topling retrievable memory compression algorithm still maintains high read (decompression) performance, so it seems that the configuration item acceptCompressionRatio does not seem to matter (set to 1.0).

##### (4). select_random_ranges retrieves 100 rows from a table
![image](https://user-images.githubusercontent.com/1574991/210160227-e2f2e552-166f-47c2-887a-992f2177881d.png)

The trend of this chart is very similar to the above picture, because it is the same query back to the table.

##### (5). select_random_ranges does not retrieve rows from a table
![image](https://user-images.githubusercontent.com/1574991/210160231-840bde35-1d89-4023-9c86-14ba70c7495c.png)

In this test without returning to the table, PolarDB has a greater advantage than MyTopling compared to the real data of wikipedia.

## (5) Test steps
You can follow this test process to reproduce the above test results. Note: The client ECS server connected to MyTopling needs to have at least 4 cores and 8G RAM, and it must be in the same availability zone as MyTopling (view it on the topling console). The VPC needs to select for-topling-XXX.

### 5.1. Get MyTopling database service
MyTopling is a cloud-native database that runs on a public cloud platform. Currently, it only supports Alibaba Cloud (we will support all mainstream public clouds in the future), and only the NAS version (the local SSD version will be launched later), so you need to use your own Alibaba Cloud Cloud account to access MyTopling database service. At the same time, due to the limitations of Alibaba Cloud's third-party application market, it does not support third-party applications as services to connect with users through the intranet, so you also need to create a topling account. In order to let you quickly start the experience, we have made a video Tutorial, after watching this video tutorial, you can follow the steps below to start testing:

### 5.2. Compile sysbench a modified by Topling
```bash
sudo yum -y install git make automake libtool pkgconfig libaio-devel mysql-devel
sudo yum -y remove sysbench # 删除系统现有的 sysbench （如果有的话）
git clone https://github.com/topling/sysbench.git
cd sysbench
./autogen.sh
./configure --prefix=/usr
make -j`nproc`
sudo make install
```

### 5.3. Execute the test
We put the script to reproduce the above test results on github, so that you can reproduce it quickly.

#### 5.3.1. get test script
```bash
git clone https://github.com/topling/sysbench-test
```
#### 5.3.2. get Wikipedia data
```bash
wget https://topling.cn/downloads/mount-test.sh && chmod +x ./mount-test.sh && ./mount-test.sh /mnt
```
Decompress the data (you need to purchase a 400G data disk on Alibaba Cloud to store the decompressed data)
```bash
zstd -d /mnt/wikipedia-flat-rand.zst -o /wikidata/wikipedia-flat-rand.txt
```
A faster and more convenient method is to use the shell syntax directly instead of saving the decompressed data:
```bash
--filename=<(while true; do zstd -d -c -q /mnt/wikipedia-flat-rand.zst; done)
```
`<(...)` will be replaced by bash with a file name, this file name is a pipe, the decompressed data is sent to this pipe, and the program (sysbench) reads the decompressed data from this pipe.

#### 5.3.3. initialize & create database
```bash
shell> mysql -h {MyToplingServer} -P 3306 -uadmin -p{Password}
mysql> create database wikipedia; -- for wikipedia file data
mysql> create database randdata;  -- for sysbench auto generated random data
```
#### 5.3.4. run sysbench
Adding `--use-file=on --filename=/path/to/wikipedia.txt` on the command line is the file test, otherwise it is the default random data test.
```bash
sysbench --report-interval=1 --db-driver=mysql --mysql-port=3306 \
          --mysql-user=root --mysql-db=sysbench --mysql-host={MyToplingServer} \
          --tables=1 --mysql_storage_engine='rocksdb default charset latin1' \
          --table-size=38508221 --rand-type=uniform --create_secondary=on \
          oltp_insert prepare
```
If the statement can be executed normally, it means that your hardware and software environment has been configured, and then you can execute a full set of test scripts.