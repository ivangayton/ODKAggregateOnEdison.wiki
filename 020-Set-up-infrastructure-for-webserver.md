##Now let's install some basic infrastructure
Assuming you've logged in again (as user "root" with password "edison", either via ssh or Screen), you're now on a command line with a basic, running Ubilinux distro connected to the internet.  Good to go.  

**Run the updater to update all of the Debian packages**

    apt-get update
    apt-get upgrade

if there are problems with packages, run

    apt-get -f update

(I once needed to do this on a Edison that had been flashed a few times, and was complaining of broken packages).

After updating packages, you should now save space by cleaning out unused packages:

    apt-get clean
    apt-get autoclean
    apt-get autoremove

**Install Java (must be Java 7)**

    apt-get install openjdk-7-jdk

It will probably ask you to confirm you want to do this, type "Y" and enter and it will proceed.  

This takes a while (depending on the speed of your internet connection).  Once again I suggest passing the time by getting some fresh air, kisses, or nachos.  Come back after 10 or 15 minutes, and if it's finished scrolling gibberish up the screen and is back in a command line, check if it worked by typing:

    java -version

It should say 'java version "1.7.0_75"' or something like it.

Again clean to save space:

    apt-get clean
    apt-get autoclean
    apt-get autoremove

**Now install Tomcat 6** 

Tomcat 6 is pretty old, but Tomcat 7 requires extra configuration for ODK Aggregate; even though it's possible to get it working there seem to be some subtle problems with updating passwords and so forth which only appear quite late in the whole process and which I don't want to deal with right now, so I'd advise that you stick with Tomcat 6 for now.

    apt-get install tomcat6

Again confirm the install with a Y.  This is pretty quick, as long as you're not on a Ugandan dial-up connection.  When it's done, reboot.  

    reboot

Now, just for fun, check if Tomcat is working by going to the IP address of the Edison, port 8080.  In case you didn't get this earlier, you can find your IP address by running the command

ifconfig

on the Edison. You should see a bunch of cryptic stuff, but one line (under the wlan0 section) should include a dotted quad like "inet addr:192.168.0.35" (the numbers will almost certainly be a bit different, particularly the last one). Then open a browser on any computer on the same network and type x.x.x.x:8080 into the address bar, with the x.x.x.x representing the IP address (the :8080 is to connect to the port that the Tomcat engine uses to communicate with the outside world).  You should get the "It works!" page of the Tomcat server.  Now install the tomcat admin utility:

    apt-get install tomcat6-admin

Now you have to get into the tomcat-users configuration file to set passwords. 

    nano /etc/tomcat6/tomcat-users.xml

From inside the editor, add the following just before the end of the file (so just before the \</tomcat-users\> at the end:

    <role rolename="manager"/>
    <role rolename="admin"/>
    <user username="admin" password="admin" roles="admin,manager"/>

or if using Tomcat 7 add the following:

    <role rolename="manager-gui"/>
    <role rolename="admin"/>
    <user username="admin" password="admin" roles="admin,manager-gui"/>

By the way, if you're using Tomcat 7 (which I don't recommend at this stage), you'll need to modify the /etc/tomcat7/context.xml file.  Go to the opening tag <Context> and add an attribute inside the opening tag so it reads thus:

    <Context useHttpOnly="false">

Now from the web browser you can access the manager webapp, which may be useful to deploy .war based apps, or maybe just to see what's running.  You may have to restart Tomcat so that the new roles take effect.

    service tomcat6 restart

Now, if all is well, you can log into the Tomcat manager webapp using the username admin and password admin (or whatever ones you put into the tomcat-users.xml configuration doc).   

**Install PostgreSQL**

PostgreSQL is a database, which ODK Aggregate will use to store and manipulate data behind the scenes.  It's often called Posgres for short.  It's a pretty advanced database, and you could use a simpler one called MySQL instead, but that requires the use of a Java-to-database connector utility that you have to download from Oracle, which means registering for an Oracle account, and basically just pisses me off.  I prefer Postgres anyway, for a lot of reasons, and it works perfectly well with ODK Aggregate.  Use Nano to create the file /etc/apt/sources.list.d/pgdg.list, 

    nano /etc/apt/sources.list.d/pgdg.list

and inside the editor, add a line for the repository 

    deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main

Save and quit Nano, and back on the command line install Postgres like this:

    apt-get install wget ca-certificates
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
    apt-get update
    apt-get upgrade
    apt-get install postgresql-9.4 postgresql-client

Now set the root password for Postgres with this set of commands that basically make you into the user "postgres" (who is allowed to muck with the database) and runs the Postgres program itself, which appears as its own command line:

    su - postgres
    psql

Add a password with this command, yes, including the slash!  It'll ask you to provide a password twice.  I've used "all4one", you can use whatever you want (but do try to remember it).  

    \password postgres
    all4one 
    all4one 

Now  get out of postgres command line and stop being the "postgres" user and get back to being root user

    \q
    exit
