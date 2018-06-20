It is all about the bandwidth.

For each Snowblossom hash, there are 6 reads of different locations in the snowfield.  The reads are only 16 bytes each, but due to how block devices work the OS/Hardware do those as 4kb reads.  That means each hash is 24k in reads.

So if you have an NVME that can in theory do 2400MB/s of reads.
So:
```
2400*1024 / 24 = 102400 hashes/sec.
```
That means the theoretical max, 102kh/s. In practice, on such an NVME I see about 1800 MB/s moved (check via dstat) and a hash rate around 88kh/s.  At that hash rate, I should be seeing a bit more transfer but that is probably OS cache hits.

Also, the 6 snowblossom PoW reads are sequential.  What it is really doing is:
``` hash -> read -> hash -> read -> ... ```

So each thread has to wait for IO to return to do some hashing to find out what the next read location is.  So to really saturate a fast IO bus you need a bunch of threads.  Way more than CPU cores.  Play around with it.

For example, to saturate my Intel 750 NVME I had to go to 128 threads.
