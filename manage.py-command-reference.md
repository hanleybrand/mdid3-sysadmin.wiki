<table id="managepyref"
border="0"
cellpadding="7"
width="100%">
<caption>
command reference
</caption>
<colgroup>
<col class="managepyrefh" />
<col class="managepyref0" />
</colgroup>
<thead>
<tr>
<th width="40%" align="right">manage.py cmd</th>
<th width="60%" align="left">help string</th>
</tr>
</thead>
<tbody>
<tr>
<th align="right">changepassword [options] </th>
<td align="left"> Change a user's password for django.contrib.auth. </td>
</tr>
<tr>
<th align="right">clean_pyc [options] </th>
<td align="left">Removes all python bytecode compiled files from the project.</td></tr>
<tr>
<th align="right">cleanup [options] </th>
<td align="left">Can be run as a cronjob or directly to clean out old data from the database (only expired sessions at the moment).</td></tr>
<tr>
<th align="right">compile_pyc [options] </th>
<td align="left">Compile python bytecode files for the project.</td></tr>
<tr>
<th align="right">compilemessages [options] </th>
<td align="left">Compiles .po files to .mo files for use with builtin gettext support.</td></tr>
<tr>
<th align="right">convert_to_south [options] </th>
<td align="left">Quickly converts the named application to use South if it is currently using syncdb.</td></tr>
<tr>
<th align="right">create_app [options] [appname] </th>
<td align="left">Creates a Django application directory structure based on the specified template directory.</td></tr>
<tr>
<th align="right">create_command [options] [appname] </th>
<td align="left">Creates a Django management command directory structure for the given app name in the current directory.</td></tr>
<tr>
<th align="right">create_jobs [options] [appname] </th>
<td align="left">Creates a Django jobs command directory structure for the given app name in the current directory.</td></tr>
<tr>
<th align="right">createcachetable [options] \<tablename\> </th>
<td align="left">Creates the table needed to use the SQL cache backend.</td></tr>
<tr>
<th align="right">createsuperuser </th>
<td align="left">Used to create a superuser.</td></tr>
<tr>
<th align="right">datamigration </th>
<td align="left">Creates a new template data migration for the given app</td></tr>
<tr>
<th align="right">dbshell </th>
<td align="left">Runs the command-line client for specified database, or the default database if none is provided.</td></tr>
<tr>
<th align="right">describe_form [options] [app.model] </th>
<td align="left">Outputs the specified model as a form definition to the shell.</td></tr>
<tr>
<th align="right">diffsettings [options]</th>
<td align="left">Displays differences between the current settings.py and Django's
    default settings. Settings that don't appear in the defaults are
    followed by "###".</td></tr>
<tr>
<th align="right">dumpdata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">dumpscript </th>
<td align="left">content</td></tr>
<tr>
<th align="right">export_emails </th>
<td align="left">content</td></tr>
<tr>
<th align="right">fixpath </th>
<td align="left">content</td></tr>
<tr>
<th align="right">flush </th>
<td align="left">content</td></tr>
<tr>
<th align="right">generate_secret_key </th>
<td align="left">content</td></tr>
<tr>
<th align="right">graph_models </th>
<td align="left">content</td></tr>
<tr>
<th align="right">graphmigrations </th>
<td align="left">content</td></tr>
<tr>
<th align="right">inspectdb </th>
<td align="left">content</td></tr>
<tr>
<th align="right">loaddata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">mail_debug </th>
<td align="left">content</td></tr>
<tr>
<th align="right">makemessages </th>
<td align="left">content</td></tr>
<tr>
<th align="right">managegroup </th>
<td align="left">content</td></tr>
<tr>
<th align="right">mdid2migrate </th>
<td align="left">content</td></tr>
<tr>
<th align="right">metadata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">migrate </th>
<td align="left">content</td></tr>
<tr>
<th align="right">mtime_cache </th>
<td align="left">content</td></tr>
<tr>
<th align="right">passwd </th>
<td align="left">content</td></tr>
<tr>
<th align="right">print_user_for_session </th>
<td align="left">content</td></tr>
<tr>
<th align="right">remove_small_media </th>
<td align="left">content</td></tr>
<tr>
<th align="right">reset </th>
<td align="left">content</td></tr>
<tr>
<th align="right">reset_db </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runfcgi </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runjob </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runjobs </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runprofileserver </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runscript </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runserver </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runserver_plus </th>
<td align="left">content</td></tr>
<tr>
<th align="right">runworkers </th>
<td align="left">content</td></tr>
<tr>
<th align="right">schemamigration </th>
<td align="left">content</td></tr>
<tr>
<th align="right">set_fake_emails </th>
<td align="left">content</td></tr>
<tr>
<th align="right">set_fake_passwords </th>
<td align="left">content</td></tr>
<tr>
<th align="right">shell </th>
<td align="left">content</td></tr>
<tr>
<th align="right">shell_plus </th>
<td align="left">content</td></tr>
<tr>
<th align="right">show_urls </th>
<td align="left">content</td></tr>
<tr>
<th align="right">solr </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sql </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlall </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlclear </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlcustom </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqldiff </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlflush </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlindexes </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlinitialdata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlreset </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sqlsequencereset </th>
<td align="left">content</td></tr>
<tr>
<th align="right">startapp </th>
<td align="left">content</td></tr>
<tr>
<th align="right">startmigration </th>
<td align="left">content</td></tr>
<tr>
<th align="right">sync_media_s3 </th>
<td align="left">content</td></tr>
<tr>
<th align="right">syncdata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">syncdb </th>
<td align="left">content</td></tr>
<tr>
<th align="right">test </th>
<td align="left">content</td></tr>
<tr>
<th align="right">testserver </th>
<td align="left">content</td></tr>
<tr>
<th align="right">thumbnails </th>
<td align="left">content</td></tr>
<tr>
<th align="right">validate </th>
<td align="left">content</td></tr>
<tr>
<th align="right">workers_service </th>
<td align="left">content</td></tr>
<tr>
<th align="right"> </th>
<td align="left">content</td></tr>