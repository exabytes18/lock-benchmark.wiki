# Test Machine 1:
* Hardware: MacBook Pro (Retina, Mid 2012)
* OS: OSX 10.13.2 (17C88) (High Sierra)
* CPU: 2.6 GHz Intel Core i7-3720QM
* RAM: 16 GB 1600 MHz DDR3

Mutex (10,000,000 iterations)

Threads | Lock+Unlock / sec | Bounces / sec
------- | ----------------- | -------------
1 | 41,883,723 | 0
2 | 366,308 | 167,343
4 | 148,682 | 148,681
8 | 150,843 | 150,840

OSSpinLock (100,000,000 iterations)

Threads | Lock+Unlock / sec | Bounces / sec
------- | ----------------- | -------------
1 | 62,914,271 | 0
2 | 62,672,113 | 5,741
4 | 32,678,327 | 587,145
8 | 30,144,726 | 1,698,954

os_unfair_lock (100,000,000 iterations)

Threads | Lock+Unlock / sec | Bounces / sec
------- | ----------------- | -------------
1 | 47,103,412 | 0
2 | 11,393,613 | 5,812
4 | 14,264,600 | 825,999
8 | 17,756,717 | 1,294,356


***


# Test Machine 2:
* Hardware: c4.8xlarge
* OS: Amazon Linux amzn-ami-hvm-2017.09.1.20171120-x86_64-gp2 (ami-a51f27c5)
* Kernel: Linux 4.9.62
* CPU: Intel(R) Xeon(R) CPU E5-2666 v3 @ 2.90GHz
* RAM: 60 GB

Mutex (10,000,000 iterations)

Threads | Lock+Unlock / sec | Bounces / sec
------- | ----------------- | -------------
1 | 44,796,357 | 0
2 | 19,348,824 | 1,477,501
4 | 9,953,768 | 2,592,741
8 | 10,268,283 | 1,640,936
16 | 12,751,435 | 1,271,670

pthread_spinlock_t (100,000,000 iterations)

Threads | Lock+Unlock / sec | Bounces / sec
------- | ----------------- | -------------
1 | 75,864,784 | 0
2 | 11,686,875 | 165,293
4 | 14,808,102 | 331,100
8 | 8,519,156 | 124,053
16 | 3,340,813 | 176,553