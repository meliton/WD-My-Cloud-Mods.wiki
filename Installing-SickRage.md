### Here's How to Install SickRage on your WD My Cloud running Firmware Release 4.04.01-112 (10/21/2015)

Kill useless process that eats up CPU cycles.

1st, stop both processes...

 ``/etc/init.d/wdmcserverd stop``        <-- stops indexing service

 ``/etc/init.d/wdphotodbmergerd stop``   <-- stops thumbnail service
 
2nd, disable permanently...

 ``update-rc.d wdphotodbmergerd disable``

 ``update-rc.d wdmcserverd disable``

 
Next, double-check 'man' folder ownership.

 When you install packages, the /var/cache/man might have 'root' ownership instead of 'man'. 

 This causes an 'fopen: Permission denied' when "Processing triggers for man-db ..."

 drwxr-sr-x 29 root root 4096 Oct 24  2013 man   <-- wrong!!!

 drwxr-sr-x 29 man  root 4096 Oct 24  2013 man   <-- right!!!
 

 To fix it, type: ``chown -R man:root /var/cache/man``


###I. Install Htop

-A much better interactive processes viewer

  ``dpkg -i htop_1.0.1-1_armhf.deb``


###II. Install Unrar

-It's needed to unrar tv shows that come down in split rars 

  ``dpkg -i unrar_4.1.4-1+deb7u1_armhf.deb``

  
###III. Install Git

-git depends...

  ``dpkg -i libcurl3-gnutls_7.26.0-1+wheezy13_armhf.deb``

  ``dpkg -i liberror-perl_0.17-1_all.deb``
  
-git recommends...(adds enhanced functions but not truly required)
  ``dpkg -i patch_2.6.1-3_armhf.deb``

 ``dpkg -i less_444-4_armhf.deb``
  
-then git... (git-man is depends)...

  ``dpkg -i git-man_1.7.10.4-1+wheezy1_all.deb``

  ``dpkg -i git_1.7.10.4-1+wheezy1_armhf.deb `` 

  
###IV. Install Python

-Basic python package

  ``dpkg -i python_2.7.3-4+deb7u1_all.deb``

-Then python-openssl... (support is depends)... 

  ``dpkg -i python-support_1.0.15_all.deb`` 

  ``dpkg -i python-openssl_0.13-2+deb7u1_armhf.deb``


###V. Clone SickRage (Get Using Git)

  ``git clone https://github.com/SickRage/SickRage.git /opt/sickrage``
  

###VI. Run SickRage (Testing)

  ``python /opt/sickrage/SickBeard.py -d``
  
-See Sickrage at port 8081 in your browser

 ie...  ``http://192.168.1.120:8081``


###VII. Run SickRage as a Service (survives reboots) 

-create sickrage config file

  ``nano /etc/default/sickrage``    <-- the config file 

  SR_USER=root                <-- I used root
  SR_GROUP=root                    <-- also root 
  SR_HOME=/opt/sickrage
  SR_DATA=/opt/sickrage
  SR_PIDFILE=/home/root/.sickrage.pid   <-- also root
  
-next, copy init script to startup folder

  ``cp /opt/sickrage/runscripts/init.debian /etc/init.d/sickrage``
  
-chmod it so it has the right attributes

  ``chmod 755 /etc/init.d/sickrage``      <--  rwx, r-x, r-x
  
-then fire it up to see if it works... options are {start|stop|restart|force-reload}

  ``/etc/init.d/sickrage start``    <-- keyword start will start the service
  
-add sickrage to system startup service to stay persistent 

  ``update-rc.d sickrage defaults``


  
****** ADDING SHOWS POSTER BUG ******
Shows --> Add Existing Shows ..., the poster cover art will not show.
To fix this, copy poster files into thumbnails folder
cp /opt/sickrage/*.poster.jpg /opt/sickrage/thumbnails 

*************************************
