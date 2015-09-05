
If you're trying to re-flash an Edison that you've already installed, you may need to wipe it first using the instructions here:

http://www.intel.com/support/edison/sb/CS-035280.htm#2

Which boils down to connecting the Edison to your computer and deleting everything on the Edison.

If running `sudo ./flashall.sh` fails to flash anything you can try logging in as `su` and running without `sudo`