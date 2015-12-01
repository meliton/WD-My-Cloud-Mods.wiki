### Here's How to Install SickRage on your WD My Cloud running Firmware Release 4.04.01-112 (10/21/2015)

To make your WD My Cloud run as fast as possible, you should permanently disable the two process that bring this NAS to it's knees: *indexing service* and *thumbnail service*. It's entirely optional but highly recommended. [Killing Useless Processes](../wiki/Killing-Useless-Processes)


 
Next, double-check 'man' folder ownership.

 When you install packages, the ``/var/cache/man`` might have 'root' ownership instead of 'man'. 

 This causes an ``'fopen: Permission denied'`` when ``"Processing triggers for man-db ..."``

 ``drwxr-sr-x 29 root root 4096 Oct 24  2013 man``   <-- wrong!!!

 ``drwxr-sr-x 29 man  root 4096 Oct 24  2013 man``   <-- right!!!
 

 To fix it, type: ``chown -R man:root /var/cache/man``


### [I. Install Unrar](../wiki/Installing-Unrar)

It's needed to unrar (unzip/decompress) TV shows that come down in ``.rar`` format. 

  ``dpkg -i unrar_4.1.4-1+deb7u1_armhf.deb``

  
### [II. Install Git](../wiki/Installing-Git)

First, the ``git`` dependencies

    dpkg -i libcurl3-gnutls_7.26.0-1+wheezy13_armhf.deb
    dpkg -i liberror-perl_0.17-1_all.deb
  
Then, the optional (but recommended) ``git`` recommends

    dpkg -i patch_2.6.1-3_armhf.deb
    dpkg -i less_444-4_armhf.deb
  
Finally ``git-man`` (manual) and then the ``git`` package

    dpkg -i git-man_1.7.10.4-1+wheezy1_all.deb
    dpkg -i git_1.7.10.4-1+wheezy1_armhf.deb

  
###III. Install Python

-Basic python package

    dpkg -i python_2.7.3-4+deb7u1_all.deb

-Then python-openssl... (support is depends)... 

    dpkg -i python-support_1.0.15_all.deb
    dpkg -i python-openssl_0.13-2+deb7u1_armhf.deb


### IV. Clone SickRage (Get Using Git)

    git clone https://github.com/SickRage/SickRage.git /opt/sickrage
  

### V. Run SickRage (Testing)

    python /opt/sickrage/SickBeard.py -d
  
-See Sickrage at port 8081 in your browser

 ie...  ``http://192.168.1.120:8081``


### VI. Run SickRage as a Service (survives reboots) 

-create sickrage config file

 ``nano /etc/default/sickrage``    <-- the config file 

    SR_USER=root                
    SR_GROUP=root                    
    SR_HOME=/opt/sickrage
    SR_DATA=/opt/sickrage
    SR_PIDFILE=/home/root/.sickrage.pid   
  
-next, copy init script to startup folder

    cp /opt/sickrage/runscripts/init.debian /etc/init.d/sickrage
  
-chmod it so it has the right attributes

  ``chmod 755 /etc/init.d/sickrage``      <--  rwx, r-x, r-x
  
-then fire it up to see if it works... options are {start|stop|restart|force-reload}

  ``/etc/init.d/sickrage start``    <-- keyword start will start the service
  
-add sickrage to system startup service to stay persistent 

  ``update-rc.d sickrage defaults``


  
****** **ADDING SHOWS POSTER BUG** ******

**Shows** --> **Add Existing Shows** ..., the poster cover art will not show.

To fix this, copy poster files into thumbnails folder

``cp /opt/sickrage/*.poster.jpg /opt/sickrage/thumbnails ``


