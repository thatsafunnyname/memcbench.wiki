    > ./memcbench -R 10000000 -r 10000000 -n 24  -h 127.0.0.1 -P 11211
    Row range: 0..10000000
    Total Requests:10000000
    Concurrent Threads:24

    ----Bench Report----
    Total Transactions:10000000
    Concurrent Threads:24
    Total Time:38075ms
    Connection Time:0ms
    Execution Time:38075ms
 
 
    > ./memcbench  -R 10000000 -r 10000000 -n 24 -s /tmp/mysql_memcached.sock ====
    Row range: 0..10000000
    Total Requests:10000000
    Concurrent Threads:24

    ----Bench Report----
    Total Transactions:10000000
    Concurrent Threads:24
    Total Time:29361ms
    Connection Time:0ms
    Execution Time:29361ms

