## MPM not Pre-fork[1]

>

Modify ```/etc/sysconfig/httpd```  the following line is **uncommented**:

    HTTPD=/usr/sbin/httpd.worker

Apache must be restarted after that, either via

    sudo apachectl restart

or 

    sudo apachectl stop

[1](http://www.jqueryin.com/2010/08/07/switching-apache-prefork-to-worker-mpm-in-rhel-centos-5x-fedora-13)