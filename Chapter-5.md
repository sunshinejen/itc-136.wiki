# Chapter 5

**Give an example of a linux bootloader:**
* The Grand Unified Bootloader (GRUB)

**Where would you configure grub?**
* It is configured in the file _/boot/grub/menu.1st_

**What are runlevels?**
* Runlevels are numbered from 0 to 6 and they are assigned a set of services that should be active.
When booted Linux enters a predetermined runlevel, which can be set.
* 0- is a transitional runlevel, it shifts the computer from one state to another, like shutting down a system or computer
* 1, s, S- Single user mode, typically used for low-level system maintenance 
* 2- A full multi-user mode with X runnung and a graphical login
* 3- A full multi-user mode with a console (non-graphical) login screen
* 4- Usually undefined by default and available for customization
* 5- Same behavior as 3, but has the addition of having X run with an XDM ( graphical login )
* 6- Used to reboot the system. The system is completely shut down and then the computer reboots.

**How would you yank (or copy) lines of text in vi?**
 * 1yy (but do not press the Enter key