# Now to turn the Edison into an access point
You'll need to install dnsmasq and hostapd.  These are programs that will allow the Edison to be an access point without requiring a router to connect to it.

    apt-get install dnsmasq

Unfortunately the version of hostapd natively installed in Ubilinux doesn't work with the hardware.  You need to upgrade to the testing version of hostapd.  Instructions about this are here: https://communities.intel.com/thread/61455 (see the bit labeled "Correct Answer).  Heres's the upshot:

Set up Ubilinux to update with the repository for the "testing" versions of various tools with this command that adds a repository of bleeding-edge packages to the sources list:

    echo deb http://ftp.us.debian.org/debian testing main contrib non-free >> /etc/apt/sources.list

Now, to avoid updating everything with testing versions (which would probably result in a total collapse of the operating system) open /etc/apt/preferences (this command will create the file if it doesn't exist),

    nano /etc/apt/preferences

And add this text in the file before saving and quitting Nano:

    Package: *
    Pin: release a=testing
    Pin-Priority: 900*

Now run an update so that the testing repos will be included in those scanned by Ubilinux when it looks for stuff to install, and install the new hostapd.

    apt-get update
    apt-get -t testing install hostapd

Now you can configure the various files that need to be fiddled to run an AP: /etc/hostapd/hostapd.conf, /etc/default/hostapd, and /etc/network/interfaces.

    nano /etc/hostapd/hostapd.conf

add an ssid name to the end (ssid=myeddie) and password wpa_passphrase=mypassword (the password must be at least 8 characters)

Now edit the hostapd default configuration:

    nano /etc/default/hostapd

Scroll down for a while until you find the line starting with DAEMON_CONF, remove the "#" at the beginning (this is called "uncommenting"; it makes the line active rather than just a non-executed comment) and modify it to read:

    DAEMON_CONF="/etc/hostapd/hostapd.conf"

Then edit /etc/network/interfaces, and uncomment the lines relevant to hostapd and add the line post-up service hostapd restart.  For some reason this seems to avoid you having to manually restart the hostapd service.  So the last block of /etc/network/interfaces looks like this:

    # And the following 4 lines are for when using hostapd...
    auto wlan0
    iface wlan0 inet static
        post-up service hostapd restart
        address 192.168.42.1
        netmask 255.255.255.0

Now reboot, and with a bit of luck (well, maybe a lot of luck) you'll see the Edison's AP broadcasting in the world!

Now we want to set up a DNS name so that you can access the server using a nme rather than four-number IP address.  Some edifying information here: https://www.linux.com/learn/tutorials/516220-dnsmasq-for-easy-lan-name-services.  

###Help needed
Basically I can't get this last bit (local DNS lookup) working reliably, which makes the whole thing less fun.  The Aggregate server needs a static IP to work properly since it begins by a redirect to a hard-coded address.  So we'll be setting up the AP with a static IP, which is OK, but now the users have to enter a dotted quad (192.168.42.1) instead of a nice easy phrase ("server" or "edison-aggregate") in their browsers.  Meh.  Oh, well, there'll be a way to get that working, just need to do some research.  
