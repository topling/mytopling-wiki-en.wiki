> [中文版 (Chinese)](https://github.com/topling/mytopling/wiki/Compatibility-To-MyRocks)

# Compatibility with MyRocks
1. MyTopling is almost fully compatible with MyRocks, and, for compatibility, the engine name of MyTopling is still called rocksdb, and the variable name of the database is still `rocksdb-xxxx`.
1. MyTopling adds several variables with sensible defaults.
1. We disabled some MyRocks features for performance and stability.

## New MySQL variables added to MyTopling
variable name | variable type | default value | explanation
------|-------|-----|-------
rocksdb_async_queue_depth|int|32|In [MRR](https://dev.mysql.com/doc/refman/8.0/en/mrr-optimization.html), the queue depth of asynchronous IO. Setting to 0 disables asynchronous IO. MRR is implemented through DB::MultiGet
rocksdb_enable_auto_sort_sst|bool|true|This option is only valid if a TableFactory named `auto_sort` is defined in mytopling's json configuration
rocksdb_reuse_iter|bool|false|Reuse Iterator objects in the same MySQL connection, but long-lived idle connections will cause memory leaks, so the default value is false
rocksdb_bulk_load_subcompactions|int|7| bulk load & create index subcompactions

## MyTopling environment variable
variable name | variable type | default value | explanation
------|-------|-----|-------
TOPLING_SIDEPLUGIN_CONF|string|null|This variable must be set, specifying the ToplingDB json/yaml configuration file path
ALWAYS_LOCK_BY_GET|bool|false|For internal debugging only, users should not set it
BULK_LOAD_DEL_TMP|bool|true|Whether to delete the temporary DB directory generated during the bulk load process, for debugging and viewing the log
TOPLINGDB_CACHE_SST_FILE_ITER|bool|false|This is the ToplingDB engine variable, specifying whether to cache the SST Iterator in the DB Iterator, generally used in conjunction with rocksdb_reuse_iter
SidePluginRepo_DebugLevel|int|0|for debugging only

## Environment variable TOPLING_IO_PROVIDER
MRR in MyTopling uses MultiGet in ToplingDB, whose bottom layer uses asynchronous IO. There are many ways to implement this asynchronous IO. The default is uring, and the options ​​are:

<table>
<tr><th>sync</th><td>directly use pread/pwrite</td></tr>
<tr><th>posix</th><td>posix aio</td></tr>
<tr><th>aio</th><td>linux native aio</td></tr>
<tr><th>uring</th><td>io uring</td></tr>
</table>

If the environment variable is not defined and the kernel is very old, the default value will become `posix`. If the environment variable is defined as uring in a very old kernel, we will respect the user's choice and consider that io uring has been backported to that old kernel.

`posix` aio is implemented through the thread pool in glibc, so we have another optional environment variable `TOPLING_IO_POSIX_THREADS` to specify the number of threads, and the default value in glib is 20.

## MyRocks features disabled by MyTopling
1. Custom CFs specified by the user via COMMENT are ignored, but do not affect the semantics of the SQL statement
   * [Column Families on Partitioned Tables](https://github.com/facebook/mysql-5.6/wiki/Column-Families-on-Partitioned-Tables)
   * [Reverse Column Families (for descending scans)](https://github.com/facebook/mysql-5.6/wiki/Schema-Design#reverse-column-families-for-descending-scans)
      * ToplingZipTable's Iterator reverse traversal is fast enough to abandon this feature
      * It should be noted that if there is an order requirement for the query results in the SQL query, you need to explicitly specify ASC or DESC
1. rocksdb_use_default_sk_cf, this option means to let the secondary index use a separate CF
1. rocksdb_enable_tmp_table, this option indicates that the temporary table also uses the rocksdb engine
