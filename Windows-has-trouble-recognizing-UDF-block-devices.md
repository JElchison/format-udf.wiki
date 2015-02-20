**UPDATE 2015-Feb-20:  Issue #7 has been closed with format-udf 1.1.0.  This wiki page is likely now OBE with the new fake MBR feature in format-udf.**

This page is meant to be a place to collect data points for [format-udf Issue #7](https://github.com/JElchison/format-udf/issues/7).  By aggregating data over time, it may be possible to isolate (or at least narrow) the scope of the issue.

Please fill in the below table with your own data.  Please follow the examples below, and be as complete and accurate as possible.

User<sup>1</sup> | Version of format-udf<sup>2</sup> | Version of udftools/newfs_udf<sup>3</sup> | OS used to run format-udf<sup>4</sup> | Type of block device<sup>5</sup> | Manufacturer, model | Total size (bytes)<sup>6</sup> | Heads<sup>6</sup> | Sectors/track<sup>6</sup> | Cylinders<sup>6</sup> | Sectors<sup>6</sup> | Logical sector size<sup>6</sup> | Physical sector size<sup>6</sup> | Minimum I/O size<sup>6</sup> | Optimal I/O size<sup>6</sup> | Result in Windows
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---
[JElchison](https://github.com/JElchison) | 1.0.0, 1.0.3 | udftools 1.0.0b3-14.2ubuntu1 | Ubuntu 14.04.1 LTS | Flash drive | Patriot XPorter XT | 4003463168 | 124 | 62 | 1017 | 7819264 | 512 | 512 | 512 | 512 | Success
[JElchison](https://github.com/JElchison) | 1.0.3 | udftools 1.0.0b3-14.2ubuntu1 | Ubuntu 14.04.1 LTS | HDD | Seagate Expansion Desktop | 2000398929920 | 255 | 63 | 30400 | 488378645 | 4096 | 4096 | 4096 | 4096 | Failure
[JElchison](https://github.com/JElchison) | 1.0.3 | udftools 1.0.0b3-14.2ubuntu1; newfs_udf | Ubuntu 14.04.1 LTS; OS X 10.10.1 | HDD | Seagate Backup Plus | 2000398933504 | 255 | 63 | 243201 | 3907029167 | 512 | 512 | 512 | 512 | Failure
[JElchison](https://github.com/JElchison) | 1.0.3 | udftools 1.0.0b3-14.3 | Ubuntu 14.10 | HDD | MaxtorOneTouch III Mini | 60011642880 | Not reported by fdisk | Not reported by fdisk | Not reported by fdisk | 117210240 | 512 | 512 | 512 | 512 | Failure
[JElchison](https://github.com/JElchison) | 1.0.3 | udftools 1.0.0b3-14.2ubuntu1 | Ubuntu 14.04.1 LTS | Flash drive | SanDisk Cruzer Micro | 2000682496 | 62 | 62 | 1016 | 3907583 | 512 | 512 | 512 | 512 | Success
[BenKennish](https://github.com/BenKennish) | 1.0.3 | udftools 1.0.0b3  | CentOS 7.0 | Flash drive | SanDisk Cruzer Edge | 64GB | ? | ? | ? | ? | 512 | 512 | 512 | 512 | Failure
<sup>1</sup> Your GitHub username. Feel free to link.

<sup>2</sup> Please only report results on this page that use the format-udf.sh tool.

<sup>3</sup> On Debian-based OSes, this can be found with ```dpkg-query -l | grep udftools```

<sup>4</sup> On Debian-based OSes, this can be found with ```lsb_release -d -s```

<sup>5</sup> This will be either "Flash drive", "HDD", or "SSD"

<sup>6</sup> On Debian-based OSes, this can be found with ```fdisk -l /dev/???```

Currently, it looks as if it appears that Windows somehow differentiates block devices according to whether they're a Flash drive or HDD.  I fear that this is an issue with Windows itself.

As a side note, using Windows to format as UDF means that the HDD is unreadable on OS X.