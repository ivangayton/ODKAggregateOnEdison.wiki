#Basic setup of Ubilinux OS on the Edison
##Flash the image

Get the Ubilinux distro here:

http://www.emutexlabs.com/ubilinux

Then install it using these instructions:

https://learn.sparkfun.com/tutorials/loading-debian-ubilinux-on-the-edison
and
http://www.emutexlabs.com/ubilinux/29-ubilinux/218-ubilinux-installation-instructions-for-intel-edison

Which basically boils down to unpacking the archive, which generates a folder called toFlash, in which there is a script called flashall.sh.  Open a terminal (if you don't know how to do that, this tutorial is not for you; you'll need someone familiar with command-line computing to help you), navigate to the toFlash folder and, before plugging the Edison into the computer, type:

    sudo ./flashall.sh

If you forget the "sudo", it will not work.  It might look like it's working, but it won't (unless you're already root on your computer, in which case you either know what you're doing already, or you're so far out to sea that this process failing will be the least of your problems).  

When the console says it's waiting for a device, connect the Edison to the computer with 2 USB cables, one for power and the other for serial communication.

Once you start this process, go away for a while; it takes 10 or 12 minutes and you really don't want to interrupt it.  Go get some fresh air, kiss your significant other, or have some nachos.

##Basic configuration: hostname and network interfaces

When the flashing is done, you should have a working basic Ubilinux (basically stripped-down Debian) distribution running on the Edison, which you can manage using a command line through a tty (teletype) interface over USB.  The easiest way to do this is with a program called Screen.  If you don't have that on your computer, you can get it like this:

    sudo apt-get install screen

To get into the tty session, connect by typing (on the host):

    screen /dev/ttyUSB0 115200

That should get you into a console running as a terminal for the Edison.  The terminal may be blank/empty at first, you might have to hit a random key (shift or return) to wake up the terminal.  You should, at some point, possibly after a long run of gibberish, get a login prompt. Log in as user root, using password edison.

### The remainder of these instructions are to by typed into the Edison's command line.  
If you don't know how to work on a UNIX command line, you will need to do a LOT of reading, or find someone who can teach you.  I'm afraid it's way beyond the scope of these instructions.

Use the Nano editing program (already on the Edison by default) to edit files on the Edison.  If you haven't used Nano before, have a look at this: http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/). If you don't want to read that here's the upshot: do your editing in Nano using the keyboard and arrow keys, push control-o then Enter to save, and control-x to quit the program and return to the command line.   

The first file to edit is /ect/network/interfaces.  Here you will instruct the Edison to listen for a wireless network, and provide it with the network name (ssid) and password.

    nano /etc/network/interfaces

This will open a file full of cryptic lines, some of which have hashmarks # in front of them.  The hashmarks are a convention for creating "comments"; they are not part of the functioning code in the file.  Some of the "comments" are actually working code that we don't want to run right now; this is called "commenting out" code.  Removing the hashmark beginning a line "uncomments" it, and it will be executed. This file actually contains many different possible network configurations, some of which are commented out and others active.  

You need to comment out the "auto usb0" line and uncomment wlan0, and specify the ssid and password for the nearest wifi access point (you are replacing the Ubilinux example defaults of "Emutex" and "passphrase").  When you're done, the interfaces file should look like this:

    # interfaces(5) file used by ifup(8) and ifdown(8)
    auto lo
    iface lo inet loopback
    
    #auto usb0
    iface usb0 inet static
        address 192.168.2.15
        netmask 255.255.255.0
    
    auto wlan0
    iface wlan0 inet dhcp
        # For WPA
        wpa-ssid virusnet
        wpa-psk lebowski  
        # For WEP
        #wireless-essid Emutex
        #wireless-mode Managed
        #wireless-key s:password
    # And the following 4 lines are for when using hostapd...
    #auto wlan0
    #iface wlan0 inet static
    #    address 192.168.42.1
    #    netmask 255.255.255.0

Note the ssid "virusnet" and password "lebowski"; these are for my own home network (though I don't actually use the password lebowski, since anyone who knows me could easily guess it).  Obviously, you should use the appropriate ssid and password for the internet connection wherever you are, since you need the Edison to get on the internet to download stuff for the next steps.  When you're done, quit Nano (control-o then Enter to save, then control-x to quit).  

Now change the hostname of your Edison, which is "ubilinux" by default, to whatever you want to call the Edison.  I'm changing it to "edison-aggregate" but you can call it whatever you wan to.  The /etc/hostname file, where the name is specified, is only one line long and simply contains the name, which is what all other devices on a network will see as the name of the edison.

    nano /etc/hostname

## reboot and check your internet connection

Now reboot the Edison with this command, after which it should wake up and find itself connected to the Internet:

    reboot

Your connection through Screen (the tty connection) should survive the reboot.  If it doesn't just log in using Screen as before.  The Edison should, if all has gone well up to now, have a connection to the internet.  Check this, and incidentally find out your IP address on your local network, using the program ifconfig: 

    ifconfig

This will spit out a bunch of text that should include your dotted-quad IP address (in the form x.x.x.x; it will be the one in wlan0, perhaps something like 192.168.1.212).  If this happens, there's a good chance that you've connected the Edison to the internet on your Wi-fi network.


---

### optional at this stage: connect via ssh

If you prefer getting the USB cables out of the setup, you can log into the Edison via SecureShell (ssh).  If you don't want to do this (there's no urgent need to do so just yet, though later it will be quite useful to be able to do it), you can continue with USB cables using Screen.  To use ssh, connect your computer to the same Wi-fi network as the Edison, and in your terminal type the following (where the x.x.x.x is the IP address the Edison told you it had):

    ssh root@x.x.x.x

By default on the newly flashed Edison the password for user "root" is "edison".  Whether you're logging in using Screen or ssh, the username and password are the same.

---
