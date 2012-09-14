<h2>Introduction</h2>
<p>Is there a need for an introduction? Probably.</p>
<blockquote>
<p>This guide is based on building a development or testing environment for
<a href="https://github.com/cit-jmu/rooibos">MDID3</a> on a virtual machine (e.g Virtual Box, VMware, etc.)
and should not be used as a guide to set up a production server as several steps are specifically
great ideas for goofing around locally but bad ideas for hosting a server.
Ok, good.  That's out of the way, let's have fun!</p>
<p>PS: You may find  <a href="https://github.com/hanleybrand/mdid3-ubinstall/wiki/Useful-Ubuntu-Utterances">Useful Ubuntu Utterances</a> & the <a href="https://github.com/hanleybrand/mdid3-ubinstall/wiki/Using-mdid3-ubinstall-scripts">Using mdid3 ubinstall scripts</a> pages useful or interesting. 
</blockquote>
<h2>Build the Foundation</h2>
<ol>
    <li>Setup a virtual machine, and install Ubuntu 10.0.4, choosing LAMP configuration during the
            install.
      <ul>
            <li>Specify 64-bit / Ubuntu 64-bit to skip vmware's "easy install" </li>
            <li>You will eventually want to be able to network from your host machine to the vm, so setting up Bridged networking is preferable </li>
            <li>If you are on a mac or otherwise prefer using a shell on your host machine, you may find it easier to also include "OpenSSH server" as an install option, so you can ssh to the vm</li>
            
              <li>Create an admin account (this document uses mdid3admin as the user
              name)</li>
      </ul>
    </li>
  <li>Install Git (non-optional)
  <pre>sudo apt-get install git-core</pre>
  </li>
  <li>Create MDID utility account (this allows mdid3 to run programs on it's
    own behalf)
  <pre>sudo adduser mdid</pre>
  </li>
  <li>Add your admin account (not the mdid utility account) to the staff group
  <pre>sudo nano /etc/group</pre>
   Find the following line and append your username (not mdid)
  <pre>staff:x:50:</pre>    
      <blockquote>
    it will look like this when you've done it
  <pre>staff:x:50:mdid3admin:</pre>
<p>(<strong>ctrl-x</strong> will exit, prompting you to "<em>save modified buffer</em>"
    (i.e. the file you have open) - type "y" and the return/enter
    key to save before exiting )</p></blockquote>
  </li>
  <li>Log out of the command line and log back in
    <hr>
  <h2>apt-get &amp; easy-install Dependencies</h2>
  </li>
  <li>First, make sure your installation is up to date
    <pre>sudo apt-get -y upgrade && install</pre></li>
  <li>Install additional Ubuntu software needed to run mdid (aka dependencies) with apt-get
  <pre>sudo apt-get install openjdk-6-jre-headless python-setuptools libjpeg62-dev /
unixodbc unixodbc-dev freetds-dev tdsodbc python-dev libmysqlclient16-dev /
python-ldap python-memcache memcached libapache2-mod-wsgi g++ mysql-server</pre></li>
  <li>Install python packages with easy-install
  <pre>sudo easy_install pyodbc mysql-python pil python-dateutil flickrapi werkzeug reportlab</pre>
     </li> 
     <hr>
<h2>Download and Install MDID3</h2>
<li>Create the directory where MDID3 will be installed
<pre>sudo mkdir /var/local/mdid
sudo chown mdid /var/local/mdid
sudo chmod 775 /var/local/mdid</pre></li>
<li>Git MDID3!
<pre>cd /var/local/mdid  git init   
git remote add rooibos git://github.com/cit-jmu/rooibos.git   
git fetch rooibos   
git merge rooibos/master
sudo chown -R mdid:staff /var/local/mdid/*</pre></li>
<li>This step may not be necessary
<pre>sudo chown -R mdid:staff /var/local/mdid/*</pre>
<h2>Setup the database</h2>
<li>
<pre>nano mdid.sql</pre>
and type this text in
<pre>CREATE DATABASE rooibos CHARACTER SET utf8;
 GRANT ALL PRIVILEGES ON rooibos.* TO rooibos@localhost
   IDENTIFIED BY 'rooibos';
 UPDATE mysql.user SET Select_priv='Y',Insert_priv='Y',
   Update_priv='Y',Delete_priv='Y',Create_priv='Y',
   Drop_priv='Y',Index_priv='Y',Alter_priv='Y'
   WHERE Host='localhost' AND User='rooibos';
 FLUSH PRIVILEGES;
 \q</pre>
</li>
<li>and then run the script with mysql
<pre>mysql -u 'root' -p &lt; mdid.sql</pre>
</li>
<li> type the following two commands at /var/local/mdid/rooibos :
<pre>python manage.py syncdb --noinput
python manage.py createcachetable cache<pre></li>
<hr>
<h2>Configure Apache &amp; mod_wsgi</h2> 
<blockquote><p>The developers of django recommend using a seperate webserver for static files on a production system<br>
See <a href="http://docs.djangoproject.com/en/dev/howto/deployment/modwsgi/">How to use Django with Apache and mod_wsgi</a> for more information</p></blockquote></li>
<li>Edit /etc/apache2/httpd.conf:
<pre>sudo cp /var/local/mdid/dist/linux/httpd.conf /etc/apache2/httpd.conf</pre></li>
<li>and add this line
<pre>WSGIScriptAlias / /var/local/mdid/rooibos/dist/linux/django.wsgi</pre>
<blockquote><p><em>note</em>: the lone forward slash is not a typo - the first "/" indicates
    that mdid will be the root of your webserver, the second path points to
    the wsgi file that inks mdid3 &amp; the apache webserver
  <em>also</em> I had to fiddle with my config file to get it to work, I'll add it to the repo
    so others can examine it</p></blockquote>
<p>This is an example if an http.conf that should work:</p>
<pre>
    alias /static/admin/ /var/local/mdid/django/contrib/admin/media/
 	alias /static/ /var/local/mdid/rooibos/static/

 	&lt;Directory /var/local/mdid/rooibos/static&gt; 		
        Order deny,allow 		
        Allow from all
 	&lt;/Directory&gt;

    &lt;Directory /var/local/mdid/django/contrib/admin/media&gt; 
        Order deny,allow
        Allow from all    
    &lt;/Directory&gt;
 	WSGIDaemonProcess mdid user=mdid group=staff threads=25
  	WSGIProcessGRoup mdid
 	WSGIScriptAlias / /var/local/mdid/dist/linux/django.wsgi

 	&lt;Directory &quot;/var/local/mdid/dist/linux&quot;&gt;
 		Order allow,deny
 		Allow from all
 	&lt;/Directory&gt;
</pre>

  </li>
  <li>Refresh the apache server (this will apply changes to server config files)

  <pre>sudo /etc/init.d/apache2 reload
</pre>

</ol>

<h2>Setup solr to run on startup</h2>

> NOTE: It has been reported on the list that this section may not be correct
> but it may have been fixed - thanks suhackett!
<ol>
<li>Type in the following command in TERMINAL to add a startup script.
<pre>sudo nano /etc/init.d/solr</pre>
</li>

<li>
try this script as a starting point (work in progress)
<pre>
#!/bin/sh -e 

# Starts, stops, and restarts solr 

SOLR_DIR="/var/local/mdid/solr" 
JAVA_OPTIONS="-jar start.jar" 
LOG_FILE="/var/local/mdid/solr/logs/startup.log" 
JAVA="/usr/bin/java" 

case $1 in 
    start) 
        echo "Starting Solr" 
        cd $SOLR_DIR 
        $JAVA $JAVA_OPTIONS 2> $LOG_FILE & 
        ;; 
    stop) 
        echo "Stopping Solr" 
        cd $SOLR_DIR 
        $JAVA $JAVA_OPTIONS --stop 
        ;; 
    restart) 
        $0 stop 
        sleep 1 
        $0 start 
        ;; 
    *) 
        echo "Usage: $0 {start|stop|restart}" >&2 
        exit 1 
        ;; 
esac
</pre></li>

<li>Create all the links to the script.
<pre>sudo update-rc.d solr defaults</pre></li>

<li>Make the startup script executable.
<pre>sudo chmod a+rx /etc/init.d/solr</pre></li>

<li>restart ubuntu
<pre>sudo reboot</pre></li>

</ol>

<p>source: http://drupal.org/node/507292</p>

<h2>Add mime type for Desktop Media Viewer installer</h2>
<p>Add this line to the Apache config file that you edited above (/etc/apache2/httpd.conf)

<code>AddType application/vnd.adobe.air-application-installer-package+zip  .air</code>

  <h2>TO DO</h2>
  <ol>
  <li> Test Relentlessly</li>
</ol>

<h2>Optional Installs</h2>

<ol>
<li>Install ubuntu desktop (<em>optional, provides a GUI you can use instead of
pure command line</em>) - note, this command will not start the desktop
automatically when complete, but the GUI will thereafter launch by
default on restart/booting after the vm is shutdown - explaining how to
change that behavior is beyond the scope of this document.

<pre>﻿﻿﻿sudo apt-get install ubuntu-desktop
</pre>
</li>
<li>This will take a while, even on a fast network connection - it's a
good thing to do before taking a break. *
When installation completes, ubuntu-desktop can be launched by typing

<pre>startx
</pre>



<h2>References</h2>

<h3>Apache / WSGI articles</h3>

<p><a href="http://jeffbaier.com/articles/installing-django-on-an-ubuntu-linux-server/">Installing Django on an Ubuntu Linux Server</a></p>
</li>
</ol><p><a href="http://library.linode.com/frameworks/django-apache-mod-wsgi/ubuntu-10.04-lucid">Build Websites with Django, Apache and mod_wsgi on Ubuntu 10.04</a></p>

<h3>solr</h3>

<p><a href="http://wiki.apache.org/solr/SolrJetty">Solr with Jetty</a></p>
    </div>
  </div>
  
  
  </div>
