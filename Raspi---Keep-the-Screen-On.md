The first thing to do is prevent the screen from turning "off" (actually just going black) after your Pi Zero has been idle for too long. This is normally a good thing, but not when you're making a Haunted Portrait! You can do this by editing the **lightdm.conf** file. In the Terminal, type:

`sudo nano /etc/lightdm/lightdm.conf`

This opens the **lightdm.conf** file in a text editor called nano.

Once this opens in nano, use the arrow keys (or mouse wheel for faster scrolling) to navigate down to the line that reads:

`[SeatDefault]`

Add a new line below that one, and type this in:

`xserver-command=X -s 0 -dpms`

That line tells the screen to never "blank" or darken.

To save and exit from nano type **ctrl+x** on the keyboard, which will lead to the question to save the file (modified buffer) or not, to which you'll reply yes by typing a **Y** for "yes". Then press return to accept the existing file name, overwriting the old version.

This file's parameters are read at system startup, so in order to invoke them, you must now restart the Pi Zero by typing: `sudo reboot`