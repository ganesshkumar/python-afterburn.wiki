**Pull the template**
```
$ faas-cli template pull https://github.com/openfaas/nodejs-afterburn
```

**Creating function**
```
# python 2
$ faas-cli new --lang python-afterburn pythonfn

# python 3
$ faas-cli new --lang python3-afterburn pythonfn
```

**Building the image**
```
$ faas-cli build -f pythonfn.yml
```

**Deploying the function**
```
$ faas-cli deploy -f pythonfn.yml
```

**Testing**
```
$ curl http://localhost:8080/function/pythonfn --data openfaas 
```

## Performance testing

**template: python3-afterburn**

```
$ ab -n 1000 -c 10 -p test_data.txt http://localhost:8080/function/pythonfn/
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
Server Port:            8080

Document Path:          /function/pythonfn/
Document Length:        46 bytes

Concurrency Level:      10
Time taken for tests:   13.037 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      148000 bytes
Total body sent:        164000
HTML transferred:       46000 bytes
Requests per second:    76.70 [#/sec] (mean)
Time per request:       130.375 [ms] (mean)
Time per request:       13.037 [ms] (mean, across all concurrent requests)
Transfer rate:          11.09 [Kbytes/sec] received
                        12.28 kb/s sent
                        23.37 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.2      0       2
Processing:    46  129  38.6    123     280
Waiting:       46  127  38.1    122     278
Total:         47  130  38.5    124     280

Percentage of the requests served within a certain time (ms)
  50%    124
  66%    140
  75%    152
  80%    160
  90%    183
  95%    203
  98%    223
  99%    236
 100%    280 (longest request)
```

**template: python3-afterburn**

```
$ ab -n 1000 -c 10 -p test_data.txt http://localhost:8080/function/pythonfn/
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
Server Port:            8080

Document Path:          /function/pythonfn2/
Document Length:        46 bytes

Concurrency Level:      10
Time taken for tests:   13.309 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      148000 bytes
Total body sent:        165000
HTML transferred:       46000 bytes
Requests per second:    75.14 [#/sec] (mean)
Time per request:       133.090 [ms] (mean)
Time per request:       13.309 [ms] (mean, across all concurrent requests)
Transfer rate:          10.86 [Kbytes/sec] received
                        12.11 kb/s sent
                        22.97 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1   0.2      0       3
Processing:    40  132  45.9    126     328
Waiting:       39  129  44.5    122     327
Total:         40  133  45.9    127     328
ERROR: The median and mean for the initial connection time are more than twice the standard
       deviation apart. These results are NOT reliable.

Percentage of the requests served within a certain time (ms)
  50%    127
  66%    145
  75%    158
  80%    168
  90%    194
  95%    219
  98%    248
  99%    266
 100%    328 (longest request)
```