#Set up and install ODK Aggregate

Download the ODK Aggregate installer for your __host__ platform (you're back on your own computer now, not in a terminal running the Edison). You will run the installer on your machine, not on the Edison.

https://opendatakit.org/downloads/download-info/odk-aggregate-v1-0-4-linux-x64-installer-run/

You'll have to run that on a non-headless machine.  So you can't run the installer on the Edison, you have to run it on your computer.  It will generate a folder containing files you need to then transfer to the Edison.

If you've downloaded the install to a UNIX machine, you may need to make it executable:

    chmod +x /path/to/installer

Double-click it to run it.  Make sure you give it the right IP address or hostname (remember I made you do that last step?).  I used all default settings, and username "odk_user" and password "all4one" for the database.  I left the database name "odk_prod" (default in the installer).  Name of instance and Aggregate Username was surveyor.  At the end of this process you'll have a .war file, a .sql file, and a readme.  The readme outlines the remaining steps reasonably well.

Copy the Postgres configuration script onto the Edison using scp (or whatever you prefer).

    scp /path/to/create_db_and_user.sql edison@192.168.0.8:/home/edison

Run that script in postgres: 

    su - postgres
    psql
    \cd /home/edison
    \i create_db_and_user.sql

a bunch of echo commands in caps appear, then you're dumped into a postgres command line with the database name as the prompt (odk_prod if you didn't modify anything).  Finished with that, get out of Postgres:

    \q 
    exit 

Move the Tomcat webapps folder onto the Home partition and symlink it, otherwise Tomcat won't have enough room to unzip the war file.

    mv /var/lib/tomcat6/webapps /home/edison
    ln -s /home/edison/webapps/ /var/lib/tomcat6/webapps

Speaking of that, a friend showed me how to delete all the .deb files that had already been installed and were taking up space; I should try to remember how to do that

Then copy the .war file over to the Edison, directly into the Tomcat webapps folder, which is cleverly hidden in /var/lib/tomcat6/webapps.

    scp /path/to/file/ODKAggregate.war root@x.x.x.x:/var/lib/tomcat6/webapps/

Restart Tomcat to load the .war file and get the server running
If it refuses to unpack, but has enough room, try uploading the .war file from the admin webapp

    service tomcat6 restart

Go to the webapp at x.x.x.x:8080/ODKAggregate and sign in as the superuser (surveyor in this case).  Default password is aggregate.  Change that (I made it all4one).  The phones just need to be pointed to x.x.x.x:8080/ODKAggregate (with the appropriate username and password) and they can grab forms and submit data.