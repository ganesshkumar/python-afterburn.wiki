## template: python-afterburn
```
$ mode=afterburn fast_fork=1 port=8081 fprocess="python2 index.py" fwatchdog
```

```
$ openfaas ab -n 1000 -c 10 -p test_data.txt http://localhost:8081/
This is ApacheBench, Version 2.3 <$Revision: 1807734 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:
Server Hostname:        localhost
Server Port:            8081

Document Path:          /
Document Length:        46 bytes

Concurrency Level:      10
Time taken for tests:   1.700 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      148000 bytes
Total body sent:        146000
HTML transferred:       46000 bytes
Requests per second:    588.32 [#/sec] (mean)
Time per request:       16.997 [ms] (mean)
Time per request:       1.700 [ms] (mean, across all concurrent requests)
Transfer rate:          85.03 [Kbytes/sec] received
                        83.88 kb/s sent
                        168.91 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.2      0       3
Processing:     2   16   2.8     16      30
Waiting:        2   16   2.8     16      30
Total:          2   17   2.7     17      30

Percentage of the requests served within a certain time (ms)
  50%     17
  66%     18
  75%     19
  80%     19
  90%     20
  95%     21
  98%     22
  99%     23
 100%     30 (longest request)
```

## template: python3-afterburn
```
$ mode=afterburn fast_fork=1 port=8081 fprocess="python index.py" fwatchdog
```

```
$ openfaas ab -n 1000 -c 10 -p test_data.txt http://localhost:8081/
This is ApacheBench, Version 2.3 <$Revision: 1807734 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:
Server Hostname:        localhost
Server Port:            8081

Document Path:          /
Document Length:        46 bytes

Concurrency Level:      10
Time taken for tests:   1.331 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      148000 bytes
Total body sent:        146000
HTML transferred:       46000 bytes
Requests per second:    751.39 [#/sec] (mean)
Time per request:       13.309 [ms] (mean)
Time per request:       1.331 [ms] (mean, across all concurrent requests)
Transfer rate:          108.60 [Kbytes/sec] received
                        107.13 kb/s sent
                        215.73 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.3      0       4
Processing:     1   13   3.1     12      33
Waiting:        1   12   3.1     12      32
Total:          2   13   3.1     13      33

Percentage of the requests served within a certain time (ms)
  50%     13
  66%     13
  75%     14
  80%     15
  90%     16
  95%     18
  98%     22
  99%     27
 100%     33 (longest request)
```
