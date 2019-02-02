## _New CPU benchmarking script and metrics will be released tomorrow, February 2, 2019._
The issue currently is that Ubuntu 16 defaults to a different version of Sysbench (tool used to benchmark CPU performance) than Ubuntu 18 does. We will have the new benchmarking steps and a more robust metric to indicate if your VPS/server can meet requirements.

***

### **_Please read: In-depth look at ZelNode specs, dates, etc: [Medium Article](https://medium.com/@ZelOfficial/zelnodes-dates-specs-network-upgrade-payout-cycles-et-al-8c5b84fbbf70)_**

### **_Please consider using the Zel DigitalOcean Referral code: [https://m.do.co/c/c9c22684c5db](https://m.do.co/c/c9c22684c5db)_**

> ### **_This guide will move to a different, permanent location after code release._**

***

Multiple DigitalOcean Droplets at the BAMF, Super, and Basic requirement levels were tested using two separate OSS benchmarking tools. Remember that the Zel Network is being created to provide enterprise-grade hardware to the ecosystem for future development, and the requirements reflect such.

Tests include:
* CPU performance via a large prime number search
* Storage drive speed check
* Storage drive IOPS check
* Benchmark tools also display system specs (e.g. total RAM, CPU family/speed) for reference

_There is also a test to determine the number of available threads for reference, but you should already know how many threads your system has available, either spec'd by the VPS provider, or resource management on bare metal_

***

## System Specifications - Differences between VPS and bare metal/co-located hardware

> **Benchmarking specs subject to change during testnet investigation. We strive to keep ZelNodes as fair as possible to stand up for the typical Zel holder.**

Having both VPS and bare metal options provides greater decentralization of the Zel Computational Network both in ownership and geographic location. It also makes it harder to establish a hardware baseline with so many system configuration and infrastructure variables. We have set standards separately for VPS and bare metal/dedicated, as described below. First, the specifications, then the benchmarking results.

### VPS Specifications (based on DigitalOcean Droplets)
Since a VPS user typically can't specify a hardware config (CPUs can vary by luck of the draw), we have provided generic VPS hardware specs as stated below. Benchmarking is based on Droplets spec'd for each ZelNode tier. Use these numbers to check if your preferred VPS provider can meet the minimum requirements to ensure payout after network activation.

**VPS hardware specs by tier**
* **BAMF** | 8vCore | 32GB RAM | 600GB SSD | 6TB total monthly bandwidth @ 100mbps+
* **Super** | 4vCore | 8GB RAM | 150GB SSD | 4TB total monthly bandwidth @ 100mbps+
* **Basic** | 2vCore | 4GB RAM | 50GB SSD | 2.5TB total monthly bandwidth @ 100mbps+

_Drive storage specs are total space of the drive. With the OS and other small necessities being part of overhead, the true usable disk space will likely be slightly under the stated values_

### Bare metal server specifications
There are a near-infinite number of possible server configurations. We are providing a baseline spec that is known to successfully meet the requirements; there are many other combinations that can meet the benchmarking requirements. Ultimately it is up to you to know if your hardware can pass. If you are unsure, please use a VPS until you are certain of which hardware to buy, this is a completely new type of network and we all will need to grow with it.

**Server specs by tier**

**BAMF:**
* CPU: Intel Xeon E5-2690v1 (circa 2012+) or better
* RAM: 32GB DDR3 or better (Xeons typically come with ECC)
* SSD: 600GB (SATA III, 6Gb/s) or better w/ I/O speeds > 200 MB/s
* Bandwidth: 6TB total up/down transfer w/ speeds of 100mbps+

**Super:**
* CPU: Intel i5/i7 with 4+ cores & hyperthreading (circa 2017+) or better 
* RAM: 8GB DDR3/4 or better
* SSD: 150GB (SATA III, 6Gb/s) or better w/ I/O speeds > 200MB/s
* Bandwidth: 4TB total up/down transfer w/ speeds of 100mbps+
* _Possible to run in NUC-style configuration_

**Basic:**
* CPU: Intel i3 2.0GHz, Haswell Gen4 family or better
* RAM: 4GB DDR3/4 or better
* SSD: 50GB (SATA III, 6 Gb/s) or better w/ I/O speeds > 200MB/s
* Bandwidth: 2.5TB total up/down transfer w/ speeds of 100mbps+
* _Possible to run in NUC-style configuration_

### Configurations other than stated above, or those wishing to run multiple nodes per chassis, should take care to benchmark before committing to a large capital investment. Also consider the costs of co-location, electricity, bandwidth, etc.

## Benchmarking of DigitalOcean Droplets

[Nench](https://github.com/n-st/nench) and [Sysbench](https://github.com/akopytov/sysbench) were used for benchmarking purposes. Nench can be called with a curl or wget command, and Sysbench can be installed via 
`apt-get install sysbench` (run update/upgrade if necessary). Instructions are courtesy of [haydenjames](https://github.com/haydenjames/bench-scripts/blob/master/README.md)

Nench tests a whole suite of parameters, we are most interested in the IOPS test for the SSDs.

Sysbench also has many possible tests. We will be using the utility to test the CPU performance and the sustained SSD access speeds. Prime number search tests the outright speed of the CPU and does not utilize things like hardware-accelerated encryption, making it a suitable performance test.

Built-in Linux data duplicator (dd) utility is used to test drive speed and overall write times.

**Benchmarking performed using Ubuntu 16.04 | Sysbench v0.4.12**

### Nench

![Nench example](https://cdn.discordapp.com/attachments/406558417386471424/539872827881422867/unknown.png)

* Command: `(curl -s wget.racing/nench.sh | bash; curl -s wget.racing/nench.sh | bash) 2>&1 | tee nench.log`
* Check: ioping: sequential read speed -> iops
* Can also check your bandwidth to multiple high speed servers

### Sysbench

![Sysbench example](https://cdn.discordapp.com/attachments/406558417386471424/539873107075268629/unknown.png)

* Command: `sysbench --test=cpu --num-threads=8 --cpu-max-prime=60000 run` **Change --num-threads to 8 for BAMF, 4 for Super, 2 for Basic tiers**
* Check: Test execution summary -> total time

### DD (data duplicator)

![dd example](https://cdn.discordapp.com/attachments/406558417386471424/539878423879745537/unknown.png)

* Command: `dd if=/dev/zero of=sb-io-test bs=1M count=10k conv=fdatasync; rm -rf sb-io-test`
* Check: Drive speed

## DigitalOcean Droplet benchmarking results

These were some of the better results we captured from DigitalOcean Droplets during testing. There are variations depending on which virtualized CPU you are assigned. 

![Droplet Benchmarking Results](https://cdn.discordapp.com/attachments/406558417386471424/539881400850186261/unknown.png)

## Minimum benchmarking requirements as captured from DO Droplets at each spec. tier.

These minimum numbers are based on statistical analysis performed on roughly 12 different Droplets per tier. The requirements below cover the range of random Droplets out to ~2.5 standard deviations, capturing roughly 99% of possible Droplet creations. We will continue to add benchmarks to the sample population during testnet release and adjust requirements if necessary. The minimums will most likely not change much from the stated values below.

> ### These specs are for Sysbench v0.4.12, which installs by default in Ubuntu 16. If you are using Ubuntu 18.xx, default Sysbench is different, and your benchmarks will not match those below. We will update benchmarking for Ubuntu 18 soon.

**BAMF (8vCore, 32GB RAM, 640GB SSD)**
* CPU | Sysbench prime total time (60,000 max prime): **< 21 seconds**
* SSD IOPS | Nench total iops: **> 700**
* SSD speed | dd speed (count=10k): **> 200 MB/s**

**Super (4vCore, 8GB RAM, 160GB SSD)**
* CPU | Sysbench prime total time (60,000 max prime): **< 55 seconds**
* SSD IOPS | Nench total iops: **> 700**
* SSD speed | dd speed (count=10k): **> 200MB/s**

**Basic (2vCore, 4GB RAM, 80GB SSD)**
* CPU | Sysbench prime total time (60,000 max prime): **< 75 seconds**
* SSD IOPS | Nench total iops: **> 700**
* SSD speed | dd speed (count=10k): **> 200MB/s**