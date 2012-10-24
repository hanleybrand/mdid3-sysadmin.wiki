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
<th align="right">createsuperuser [options] </th>
<td align="left">Used to create a superuser.</td></tr>
<tr>
<th align="right">datamigration [options]  </th>
<td align="left">Creates a new template data migration for the given app</td></tr>
<tr>
<th align="right">dbshell [options]  </th>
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
<th align="right">dumpdata [options] [appname appname.ModelName ...] </th>
<td align="left">Output the contents of the database as a fixture of the given format (using each model's default manager).</td></tr>
<tr>
<th align="right">dumpscript [options] [appname ...] </th>
<td align="left">Dumps the data as a customised python script.</td></tr>
<tr>
<th align="right">export_emails [options] [output file] </th>
<td align="left">Export user email address list in one of a number of formats.</td></tr>
<tr>
<th align="right">fixpath  [options] </th>
<td align="left">Fixes storage (resource) paths after migration or other move of image files</td></tr>
<tr>
<th align="right">flush </th>
<td align="left">Executes ``sqlflush`` on the current database.</td></tr>
<tr>
<th align="right">generate_secret_key </th>
<td align="left">Generates a new SECRET_KEY that can be used in a project settings file.</td></tr>
<tr>
<th align="right">graph_models </th>
<td align="left">Creates a GraphViz dot file for the specified app names.  You can pass multiple app names and they will all be combined into a single model.  Output is usually directed to a dot file.</td></tr>
<tr>
<th align="right">graphmigrations </th>
<td align="left">Outputs a GraphViz dot file of all migration dependencies to stdout.</td></tr>
<tr>
<th align="right">inspectdb </th>
<td align="left">Introspects the database tables in the given database and outputs a Django model module. </td></tr>
<tr>
<th align="right">loaddata </th>
<td align="left">Installs the named fixture(s) in the database.</td></tr>
<tr>
<th align="right">mail_debug </th>
<td align="left">Starts a test mail server for development.</td></tr>
<tr>
<th align="right">makemessages </th>
<td align="left">Runs over the entire source tree of the current directory and pulls out all strings marked for translation. It creates (or updates) a message file in the conf/locale (in the django tree) or locale (for project and application) directory.</td></tr>
<tr>
<th align="right">managegroup </th>
<td align="left">Creates groups, manages memberships and optionally creates associated storage and collection</td></tr>
<tr>
<th align="right">mdid2migrate </th>
<td align="left">Migrates database from MDID2</td></tr>
<tr>
<th align="right">metadata </th>
<td align="left">content</td></tr>
<tr>
<th align="right">migrate </th>
<td align="left">Manages media metadata<br>
Available commands: refresh</td></tr>
<tr>
<th align="right">mtime_cache </th>
<td align="left">Add or remove all mtime values from the cache
</td></tr>
<tr>
<th align="right">passwd </th>
<td align="left">Clone of the UNIX program ``passwd'', for django.contrib.auth.</td></tr>
<tr>
<th align="right">print_user_for_session </th>
<td align="left">print the user information for the provided session key. this is very helpful when trying to track down the person who experienced a site crash.</td></tr>
<tr>
<th align="right">remove_small_media </th>
<td align="left">Removes unneeded media objects migrated from MDID 2</td></tr>
<tr>
<th align="right">reset </th>
<td align="left">Executes ``sqlreset`` for the given app(s) in the current database.</td></tr>
<tr>
<th align="right">reset_db </th>
<td align="left">Resets the database for this project.</td></tr>
<tr>
<th align="right">runfcgi </th>
<td align="left">  Run this project as a fastcgi (or some other protocol supported by flup) application. To do this, the flup package from http://www.saddi.com/software/flup/ is required.</td></tr>
<tr>
<th align="right">runjob </th>
<td align="left">Run a single maintenance job.</td></tr>
<tr>
<th align="right">runjobs </th>
<td align="left">Runs scheduled maintenance jobs.</td></tr>
<tr>
<th align="right">runprofileserver </th>
<td align="left">Starts a lightweight Web server with profiling enabled.</td></tr>
<tr>
<th align="right">runscript </th>
<td align="left">Runs a script in django context.</td></tr>
<tr>
<th align="right">runserver </th>
<td align="left">Starts a lightweight Web server for development.
</td></tr>
<tr>
<th align="right">runserver_plus </th>
<td align="left">Starts a lightweight Web server for development.</td></tr>
<tr>
<th align="right">runworkers </th>
<td align="left">Starts Gearman compatible workers
</td></tr>
<tr>
<th align="right">schemamigration </th>
<td align="left">Creates a new template schema migration for the given app
</td></tr>
<tr>
<th align="right">set_fake_emails </th>
<td align="left">DEBUG only: give all users a new email based on their account data ("%(username)s@example.com" by default). Possible parameters are: username, first_name, last_name</td></tr>
<tr>
<th align="right">set_fake_passwords </th>
<td align="left">DEBUG only: sets all user passwords to a common value ("password" by default)</td></tr>
<tr>
<th align="right">shell </th>
<td align="left">Runs a Python interactive interpreter. Tries to use IPython, if it's available.</td></tr>
<tr>
<th align="right">shell_plus </th>
<td align="left">Like the 'shell' command but autoloads the models of all installed Django apps.</td></tr>
<tr>
<th align="right">show_urls </th>
<td align="left">Displays all of the url matching routes for the project.</td></tr>
<tr>
<th align="right">solr </th>
<td align="left">Updates the Solr index<br>
Available commands: optimize|index|reindex|rebuild|clean|clear</td></tr>
<tr>
<th align="right">sql </th>
<td align="left">Prints the CREATE TABLE SQL statements for the given app name(s).
</td></tr>
<tr>
<th align="right">sqlall </th>
<td align="left">Prints the CREATE TABLE, custom SQL and CREATE INDEX SQL statements for the given model module name(s).
</td></tr>
<tr>
<th align="right">sqlclear </th>
<td align="left">Prints the DROP TABLE SQL statements for the given app name(s).
</td></tr>
<tr>
<th align="right">sqlcustom </th>
<td align="left">Prints the custom table modifying SQL statements for the given app name(s).
</td></tr>
<tr>
<th align="right">sqldiff </th>
<td align="left">Prints the (approximated) difference between models and fields in the database for the given app name(s). <br>It indicates how columns in the database are different from the sql that would
be generated by Django. This command is not a database migration tool. (Though
it can certainly help) It's purpose is to show the current differences as a way
to check/debug ur models compared to the real database tables and columns.</td></tr>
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