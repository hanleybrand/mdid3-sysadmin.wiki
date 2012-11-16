## MPM not Pre-fork

Modify ```/etc/sysconfig/httpd```  the following line is **uncommented**:

    HTTPD=/usr/sbin/httpd.worker

Apache must be restarted after that, either via

    sudo apachectl restart