# Set up an ODK Aggregate server on an Intel Edison

I'm doing this from an Ubuntu laptop.  If you're using Windows or OSX, you'll probably have to do some different stuff, at least up until the point where you've got the operating system installed on the Edison.

Get the Ubilinux distro here:

http://www.emutexlabs.com/ubilinux

Then install it using these instructions:

https://learn.sparkfun.com/tutorials/loading-debian-ubilinux-on-the-edison
and
http://www.emutexlabs.com/ubilinux/29-ubilinux/218-ubilinux-installation-instructions-for-intel-edison

Which basically boils down to unpacking the archive, which generates a folder called toFlash, in which there is a script called flashall.sh.  In your terminal, navigate to the toFlash folder and, before plugging the Edison into the computer, type:

**sudo ./flashall.sh**

When the console says it's waiting for a device, connect the Edison to the computer with 2 USB cables (turns out it's one for power and the other for serial).

Install Screen on the host if you don't already have it; alternately install and learn to use PuTTY, which is probably better, but Screen works just fine for this purpose.

sudo apt-get install screen

Connect by typing (on the host):

screen /dev/ttyUSB0 115200

That should get you into a console running as a terminal for the Edison.  The terminal may be blank/empty at first, you might have to hit a random key (return works) to wake up the terminal.  You should, at some point, possibly after a long run of gibberish, get a login prompt. Log in as user root, password edison.

Set up the wireless by editing /etc/network/interfaces, commenting out auto usb0 and uncommenting wlan0, and sticking in the ssid and password for the nearest wifi access point.

Change the hostname by editing /etc/hostname (change the 'ubilinux' to whatever you want to call the Edison ('edison-aggregate' in my example).

Reboot the Edison with this command:

reboot -h

From the tty connection, run ifconfig to get your IP address (it will be the one in wlan0).  Then you can connect via ssh, or reconnect with the USB cables if for some reason you can't ssh in.  Connect your computer to the same Wi-fi network as the Edison, and in your terminal type the following (where the x.x.x.x is the IP address the Edison told you it had):

ssh root@x.x.x.x

By default on the newly flashed Edison the username is root, password edison.

## The remainder of these instructions are to by typed into the Edison's command line.  
If you don't know how to work on a UNIX command line, you will need to do a LOT of reading, or find someone who can teach you.  I'm afraid it's way beyond the scope of these instructions.

Run the updater to update all of the Debian packages

apt-get update

if there are problems with packages, run apt-get -f update (this happened once to me on a Edison that had been flashed a few times)

Now to install ODK Aggregate!

Install Java (must be Java 7)

apt-get install openjdk-7-jdk

check if it worked by typing 

java -version

It should say 'java version "1.7.0_75"' or something like it

Tomcat6 (Tomcat 7 apparently requires extra configuration for ODK Aggregate; even though it's possible to get it working there seem to be some subtle problems with updating passwords and so forth which I don't want to deal with right now, so stick with Tomcat6).

apt-get install tomcat6

Check if Tomcat is working by going to the IP address of the Edison, port 8080 (x.x.x.x:8080).  You should get the "It works!" page of the Tomcat server.  Now install the tomcat admin utility

apt-get install tomcat6-admin

Now you have to get into the tomcat-users configuration file to set passwords. Use the Nano editing program (already on the Edison by default) to edit the file: 

nano /etc/tomcat6/tomcat-users.xml

From inside the editor, add the following:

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

Now install Postgres.  You could use MySQL instead, but that requires the use of a Java-to-database connector utility that you have to download from Oracle, which means registering for an Oracle account, and basically just pisses me off.  I prefer Postgres anyway, for a lot of reasons, and it works perfectly well with ODK Aggregate.  Use Nano to create the file /etc/apt/sources.list.d/pgdg.list, 

nano /etc/apt/sources.list.d/pgdg.list

and inside the editor, add a line for the repository 

deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main

apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
apt-get update
apt-get upgrade
apt-get install postgresql-9.4 postgresql-client

Set the root password for Postgres
su - postgres
psql
\password postgres
all4one 
_or whatever
all4one 
again
\q 
to get out of postgres command line
exit  
to get back to root user

# Now you need to get your Edison set up on the correct network, and establish a static IP address for it.  ODK Aggregate has a nasty requirement of a static IP address, without which it goes no further than a splash screen redirecting you to whatever it expects to be its permanent IP address.  My advice: set up a small wireless router just for the Edison network, and reserve a static IP for it on that router.  If you use OpenWRT (which I do, and instructions for setting that up should be included separately), you can also put an alias so that instead of an IP address you can put the hostname of the Edison (i.e. edison-aggregate) that will alias to the appropriate IP address.  

# Re-edit your /etc/network/interfaces to connect the network you will use when operating the Edison, and get either the IP address, or, if you've set up an OpenWRT network properly (you'll know if you have), the hostname.  

# Download the ODK Aggregate installer for your host platform (NOT for linux, necessarily). You will run the installer on your machine, not on the Edison.

https://opendatakit.org/downloads/download-info/odk-aggregate-v1-0-4-linux-x64-installer-run/

# Now you'll have to run that on a non-headless machine.  So you can't run the installer on the Edison, you have to run it on your computer.  It will generate a folder containing files you need to then transfer to the Edison.

chmod +x /path/to/installer

# Double-click it in the GUI to run it.  Make sure you give it the right IP address or hostname (remember I made you do that last step?).  I used all default settings, and username "odk_user" and password "all4one" for the database.  I left the database name "odk_prod" (default in the installer).  Name of instance and Aggregate Username was surveyor.  At the end of this process you'll have a .war file, a .sql file, and a readme.  The readme outlines the remaining steps reasonably well.

// Copy the configuration script onto the Edison using scp (or whatever you prefer).

scp /path/to/ODK\ Aggregate/create_db_and_user.sql edison@192.168.0.8:/home/edison

// run postgres 

su - postgres
psql
# postgres command line appears
\cd /home/edison
\i create_db_and_user.sql
# a bunch of echo commands in caps appear, then you're dumped into a postgres command line with the database name as the prompt
\q # to get out of postgres
exit # to get out of the postgres user and back to root

# move the Tomcat webapps folder onto the Home partition and symlink it, otherwise Tomcat won't have enough room to unzip the war file

mv /var/lib/tomcat6/webapps /home/edison
ln -s /home/edison/webapps/ /var/lib/tomcat6/webapps

# speaking of that, Ping showed me how to delete all the .deb files that had already been installed and were taking up space; try to remember how to do that

# Then copy the .war file over to the Edison, directly into the Tomcat webapps folder, which is cleverly hidden in /var/lib/tomcat6/webapps.

scp /home/ivan/Documents/Linux\ utilities/Edison/Installer\ results/ODK\ Aggregate/ODKAggregate.war root@192.168.0.8:/var/lib/tomcat6/webapps/

# Restart Tomcat to load the .war file and get the server running
# If it refuses to unpack, but has enough room, try uploading the .war file from the admin webapp

service tomcat6 restart

# Go to the webapp at i.p.add.ress:8080/ODKAggregate and sign in as the superuser (surveyor in this case).  Default password is aggregate.  Change that (I made it all4one).  The phones just need to be pointed to i.p.add.ress:8080/ODKAggregate (with the appropriate username and password) and they can grab forms and submit data.

# current alias using the Buendia server as an AP is http://edison-aggregate:8080/ODKAggregate

# Now to turn the Edison into an access point

apt-get install dnsmasq

# Unfortunately the version of hostapd in Ubilinux doesn't work with the hardware.  You need to upgrade to the testing version of hostapd.  Instructions about this are here: https://communities.intel.com/thread/60081.  Heres's the summary:

echo deb http://ftp.us.debian.org/debian testing main contrib non-free >> /etc/apt/sources.list

# Then, add an apt preference such that you don't update ALL your packages to testing versions. Unless you're into that kind of thing, I guess. As root, add these lines to /etc/apt/preferences (create the file if it doesn't exist).

Package: *
Pin: release a=testing
Pin-Priority: 900

# Now update packages so that the new hostapd will be in the visibe repos, and install it.

apt-get update
apt-get -t testing install hostapd

# Now you can configure the various files that need it: /etc/hostapd/hostapd.conf, /etc/default/hostapd, and /etc/network/interfaces.

nano /etc/hostapd/hostapd.conf
# add an ssid name to the end (ssid=eddie) and password wpa_passphrase=plumpynut #must be at least 8 characters

# another thing
nano /etc/default/hostapd
# Uncomment the DAEMON_CONF line and modify it to read:
DAEMON_CONF="/etc/hostapd/hostapd.conf"

# also edit /etc/network/interfaces, and uncomment the lines relevant to hostapd and add the line post-up service hostapd restart.  For some reason this seems to avoid you having to manually restart the hostapd service.  So the last block of /etc/network/interfaces looks like this:

# And the following 4 lines are for when using hostapd...
auto wlan0
iface wlan0 inet static
    post-up service hostapd restart
    address 192.168.42.1
    netmask 255.255.255.0

# Now reboot, and with a bit of luck (well, maybe a lot of luck) you'll see the Edison's AP broadcasting in the world!

# now we want to set up a DNS name so that you can access the server using a nme rather than four-number IP address.  Some edifying information here: https://www.linux.com/learn/tutorials/516220-dnsmasq-for-easy-lan-name-services.  

# Basically can't get this.  Makes the whole thing useless; the fucking Aggregate server won't work... Oh, wait, I can make the aggregate server work with its own static ip and refer to it from the nginx server... hmm...


