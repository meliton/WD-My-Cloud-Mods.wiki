### Man Folder Bug Fix on Version 04.xx.xx Firmware

I'm not sure when this bug was introduced. I've seen references on WD's Support Site on folder ownership issues with versions as early as ``03.xx.xx`` so it's no surprise that you'll need to be on the lookout when you start modding your NAS.

#### Checking ``man`` Folder Ownership

When you install packages, the ``/var/cache/man`` might have ``root`` ownership instead of ``man`` 

This causes an ``fopen: Permission denied`` when ``Processing triggers for man-db ...``

#### To check if your firmware has this permission bug, 

``ls -l /var/cache/ | grep "man"``

#### Output
  `` drwxr-sr-x 29 root root 4096 Oct 24  2013 man`` <-- BAD !!!

  `` drwxr-sr-x 29 man  root 4096 Oct 24  2013 man`` <-- GOOD !!!
 

#### To fix it, type: 
``chown -R man:root /var/cache/man``

