##All About WD My Cloud

Western Digital sells a consumer grade, single drive, NAS box called ***My Cloud - Personal Cloud Storage***. 

>My Cloud allows you to keep all your content in one safe place at home or your office. No monthly fees. No limits.
>

#### Supported models include:

    WD My Cloud WDBCTL0020HWT NAS Server 2 TB
    WD My Cloud WDBCTL0030HWT NAS Server 3 TB
    WD My Cloud WDBCTL0040HWT NAS Server 4 TB
    WD My Cloud WDBCTL0060HWT NAS Server 6 TB
    WD My Cloud WDBCTL0080HWT NAS Server 8 TB


#### Hardware Specs

The NAS box runs a variant of Debian Wheezy/Jessie that runs on a ***Mindspeed Comcerto 2000 (M86261G-12)*** dual-core ARM Cortex-A9 Communication Processor running at 650 MHz.

The Gigabit Ethernet port is a ***Broadcom BCM54612E*** Gigabit Ethernet transceiver and it also has a USB 3.0 port on the back.

It has **256 MB** of ***Samsung K4B2G1646E DDR3 RAM*** and ***512 MB of Winbound 25X40CL flash***.
 
They run WD Red Drives: 2 TB (WD20EFRX), 3 TB (WD30EFRX), 4 TB (WD40EFRX), and 6 TB (WD60EFRX).

#### Mod-ability

Since these NAS boxes are running an open source GNU Linux distro, their source code ***MUST*** be made available to end users, as per open-source licensing agreements. 

It can be downloaded from WD's Support website. It's called <a href="http://support.wdc.com/downloads.aspx?p=233&lang=en" target="_blank">WD My Cloud GPL Source Code - Supports 04.xx.xx </a>.

From what users are saying, it's a lot tougher to compile packages running on firmware 04.xx.xx since WD changed the way their toolkit compiles packages. They changed from 4K memory pages to 64K memory pages so you cannot just ``apt-get install`` software. You'll need to cross-compile the source code on a Debian/Ubuntu system specifically for the armhf processor in 64K page memory mode.

I've already done quite a bit of the dirty work since you can just download the ``.deb`` packages from the ``Files`` folder in this repository and install with ``dpkg -i <package-name>`` what you need to get your NAS box to learn new tricks.

I will continue to update packages, as needed, and put out as much info to help you out. If there are any packages you would like to see, let me know.

I've included a [References](../wiki/References) page in the wiki on where I picked up these tricks if you want to check things out there as well. 


 


