### Git:  A Free and Open Source Distributed Version Control System

#### To Install

Resolve the ``git`` dependencies by first installing 

    dpkg -i libcurl3-gnutls_7.26.0-1+wheezy13_armhf.deb
    dpkg -i liberror-perl_0.17-1_all.deb
  

Git has the following recommendations which adds enhanced functions but not truly required

    dpkg -i patch_2.6.1-3_armhf.deb
    dpkg -i less_444-4_armhf.deb
  
Then install the ``git`` package (``git-man`` is another dependency)

    dpkg -i git-man_1.7.10.4-1+wheezy1_all.deb
    dpkg -i git_1.7.10.4-1+wheezy1_armhf.deb


***

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. Git is easy to learn and has a tiny footprint with lightning fast performance.

We use ``git`` to update programs that are stored in a GitHub repository like ***SickRage*** and ***CouchPotato***. Once installed, these programs can then be updated by a simple ``git pull``
