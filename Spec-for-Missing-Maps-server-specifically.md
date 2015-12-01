# Manson Unit Micro-server specification

N.B. While based on the some of the work of the Electronic Medical Records in Emergencies (EMR-E) projects, this micro-server is a different project altogether, and is a general-purpose access point, web server, and specifically includes functionality to implement fully offline OpenDataKit (ODK) surveys/mapping.

The first configuration of this server is to be an ODK Aggregate server (details below).  However, there are a number of other local services that we may wish to run on the server (DHIS2 and OpenMapKit come to mind, as does a local shared storage drive), so the basic server setup does not include Aggregate, which is added as a separate step at the end.

## Server parameters

### Mandatory

#### Software

  * Based on an Intel Edison, running the Ubilinux operating system (alternately using Yocto Linux with a Debian distribution in a chroot folder)
  * Configurable as either an access point with a DNS server, or as a client on the local network
  * Running a Tomcat servlet engine (specifically needed to run ODK Aggregate)
  * Running an Nginx web server for a welcome page
  * Essential software available for download on the welcome page
  * Root access via ssh

#### Hardware

  * Edison stack (probably from Sparkfun) with a base block, SD card block, GPIO block, battery block (possibly with a larger battery added for longer runtime).
  * Integrated battery with >24h operation time and <6h charging time (we will instruct field teams that the server must be charged once per day to avoid an unplanned shutdown).
  * All parts procured off-the-shelf with minimal technical assembly required
  * Nice clean box with shock absorption foam and receptacles for charging the battery without removing the server from the box
  * 64GB or more micro SD storage

### Optional but strongly desirable

  * Indicator lights for server status
  * Externally mounted button for soft shutdown to protect databases (triggers a script that shuts down the server allowing the user to safely cut the power)
  * 12V charging option (step-down circuit to accept power from a car battery and some kind of external plug to get that power)
  * External power switch, which can't easily be accidentally turned of, is clearly labelled "don't cut the power until you've hit the shutdown button and the appropriate lights are displaying to show that the server is ready for shutdown".

### Optional but not urgent

  * External button to switch between access point and client mode
  * Small external screen for more complex status display
  * Piratebox-style file sharing (basically a tiny local drubs)
  * A few other server engines to complement the Tomcat (Django comes to mind)

## Setup

The server should be made as simple as possible to set up and configure by a non-expert user.  The target skill level should be that of a typical MSF national IT staff.  This may be a bit of a moving target, and varies quite a bit by country, but is nevertheless what we should achieve if possible. Installation should be possible from a Windows machine, either by running a script or by flashing a stock image which can then be customised; the latter is preferable as it can be done in the absence of a good internet connection). 

The setup process should be reliable (always work if the user does it correctly), complete in a reasonable amount of time (<90 minutes), and result in a finished product that can be simply turned on in the field and immediately begin working.

The software setup should consist of three discrete parts:

  1. Flashing the Edison with the operating system and adding the scripts that will run locally from the Edison.
  2. Running a script locally on the Edison that sets up the various frameworks needed (Java, the Nginx server, the Tomcat and other engines, and so forth). 
  3. Applying the specific configuration for a given task (e.g. an ODK Aggregate server for a particular project location).  

Keeping these three parts separate ensures our ability to re-purpose the server easily.  

## Specifics for an ODK Aggregate instance

This is the first and currently most important use-case for the server. 

When conducting surveys or mapping, depending on the internet is a huge hassle; it means that all surveyors must find a way onto the internet.  This either means expensive and finicky 3G (or even 2G) connections, or providing a Wifi connection for everyone (which tends to result in a lot of phones downloading a lot of random updates, music, pornography, and social media posts). Even when it works, it's a silly requirement to connect to the internet to transfer data across 3 metres.  

The Missing Maps ODK Aggregate Micro-server eliminates the necessity for the surveyors to access the internet at any time, allowing them to download the survey software (ODK Collect) from the micro-server, access and download the blank surveys, and upload completed surveys simply by connecting to the local access point provided by the server.  

#### The installation includes:

  * An ODK Aggregate instance running on Tomcat
   * With an appropriate administrative account for the survey administrator, who can author, view, manage, and download blank and completed surveys,
   * and an unprivileged user account for surveyors that only allows them to download blank surveys and upload completed ones, not to see the surveys completed by others.
  * A DHCP server that gives out IP address to itself and all clients, reserving 192.168.0.1 for itself
  * A DNS nameserver that allocates the name "server" to the IP address of the server itself, such that anyone connected to the server's Wifi Access Point can simply type "server" into a browser address bar and see the welcome page.
  * Speaking of that, an Nginx server with a welcome page containing links to:
   * An ODK Collect .apk file
   * An OSMAND~ .apk file (the one from the F-Droid repository, which doesn't contain any download restrictions or prompt to pay for the full version and is identified by the tilde~ at the end of the name)
   * A map file for the relevant region in obf format (for OSMAND to use)
   * A set of instruction pages describing how to make use of all that stuff
     * For example, instructions how to Configure Platform Settings in ODK collect to connect to the local Aggregate server.

#### Optional stuff that would be great to set up

  * A recompile of ODK Collect with the default URL already pointing to the server
  * A page with a locally-hosted Dropbox-style file sharing bin (perhaps an Owncloud or Seafile instance?).
