## Installing Transmission Torrent Client

#### First, let's resolve some dependencies for -cli and -daemon

    dpkg -i libminiupnpc5_1.5-2+deb7u1_armhf.deb
    dpkg -i libnatpmp1_20110808-3_armhf.deb

#### Install files in this order

    dpkg -i transmission-common_2.52-3+nmu2_all.deb
    dpkg -i transmission-cli_2.52-3+nmu2_armhf.deb
    dpkg -i transmission-daemon_2.52-3+nmu2_armhf.deb
  
#### The last command starts the transmission-daemon service, so we need to stop it

    /etc/init.d/transmission-daemon stop
  
#### Next, add the shares (and chmod it) for transmission to use.

    mkdir /shares/transmission               # <-- main transmission folder
    mkdir /shares/transmission/downloads     # <-- scratch space for active downloads
    mkdir /shares/transmission/finished      # <-- completed downloads folder
    chmod -R 777 /shares/transmission        # <-- make sure everyone can read/write to them

#### Although shares are created, WD My Cloud is not sharing them. To fix this:

http to WD MyCloud --> click Shares, then add a share called 'transmission'

#### Test run transmission: Specify username, password, download path and location of config file

    transmission-daemon -f -t -u user -v password 
    -w /shares/transmission/finished                       # <-- sets download folder
    --incomplete-dir /shares/transmission/downloads        # <-- sets incomplete download folder
    -g /etc/transmission-daemon/                           # <-- sets configuration directory
    -a 192.168.*.*                                         # <-- sets rpc-whitelist to Class C subnet
  
  
#### Shutdown service and edit config file to allow any IP to connect to transmission

  Ctrl+C        <-- shutdown daemon (-f option runs process in the foreground)
