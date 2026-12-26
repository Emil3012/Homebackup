# Homebackup (v1.6)

> **TESTING – NOT YET FOR PRODUCTION USE !**
> We are actively looking for beta testers on Linux (x86_64). Feel free to try it out and report any issues or ideas!

**Homebackup** is a lightweight, fast, dependency-free personal backup assistant for Linux written in Free Pascal. It continuously collects new and modified files from your `/home/<your-user>/` directory and saves versioned copies with millisecond timestamps—so you never lose a config file, script, or project draft again.

* **Authors:** `emil3012`, `gemini ai`
* **License:** GNU General Public License v3.0 (`GPLv3`)
* **Download v1.6 Pre-release Binary (Linux x86_64):** [Download `homebackup`](https://github.com/Emil3012/Homebackup/releases/download/v1.6/homebackup) (or extract the full source code directly from the binary via `homebackup code > homebackup.pas`).

---

## Quick Reference & Manual

```text
TESTING - NOT YET FOR PRODUCTION USE !

Homebackup v1.6 --- Authors: emil3012, gemini ai --- License: GPLv3
----------------------------------------------------------------------------------
https://github.com/Emil3012/Homebackup/releases/tag/v1.6


INFOTEXT 1:

usage: homebackup <command> [minutes]

quick call:
  homebackup help
  homebackup code
  homebackup internal
  homebackup internal 5
  homebackup external
  homebackup unlock


IMPORTANT - what this tool is (and what it is NOT):
  This is NOT a full Linux operating system backup (use Timeshift or similar for the OS).
     -----> Homebackup is your personal backup assistant. <-----
  It backs up all of your personal user files, settings, configs, and inputs from your
  /home/<your-user>/ directory - including hidden dotfiles and unusual locations.
     -----> Everything you enter is backed up. <-----
  (Tip: If you use Timeshift, exclude /home/<your-user>/homebackup in Timeshift filters.)


DATA SECURITY WARNING:
  As this is a backup tool, it might backup your sensitive data. You might not even be able
  to find backup rather than to stop it. Only use computers where you trust the administrator.
  Homebackup can be compared to Microsoft Recall. Difference: It monitors not the monitor but
  the harddisk. Result is the same. BE AWARE: GOT DOUBTS? NOT USE !!!


What it does:

help: shows this help screen.
code: ejects the tool's source code to terminal. Catch with: homebackup code > homebackup.pas
unlock: removes a stale lock folder if a previous run was interrupted abnormally.

internal [minutes]: copies all new or changed files from /home/<your-user>/ and subdirectories
  to /home/<your-user>/homebackup.
  Without [minutes], it runs once and exits.
  With [minutes] (e.g. "homebackup internal 5"), it stays open in the terminal, waits the
  given number of minutes AFTER each finished run, and repeats until you press Ctrl+C.
  Within /home/<your-user>/homebackup a complete directory tree will be erected.
  Each file will be copied to its original position.
  To keep many versions of each single file, a timestamp is added to each filename:
  example: hans_im_glück.txt  ---->  hans_im_glück_2027-03-18_16-44-12-869.txt
  This enables many versions of the same file in the same directory.
  (Symlinks, sockets, and special device files are skipped automatically.)
  Stops safely before less than 3 GB free space remain on the target drive.

excluding folders (top-level AND subfolders):
  There are folders in the home directory that should not be copied,
  for example /home/<your-user>/homebackup or /home/<your-user>/pika-backup.
  To exclude any folder in your homedirectory, create an empty marker folder inside:
     /home/<your-user>/homebackup starting with "not_copy-":
     /home/<your-user>/homebackup/not_copy-homebackup            (created automatically)
     /home/<your-user>/homebackup/not_copy-.cache                (created automatically)
     /home/<your-user>/homebackup/not_copy-pika-backup           (excludes ~/pika-backup)
  For deeper subfolders, use double underscores "__" instead of "/":
     /home/<your-user>/homebackup/not_copy-.local__share__Trash    (excludes ~/.local/share/Trash)

Hint: Better keep the trash.

external: copies /home/<your-user>/homebackup to an external medium (USB stick, hard drive, SSD, NAS).
  Note: Under Linux, plug in your drive and click it once in your file manager (also after a
  reboot!) so it is mounted before running "homebackup external".
  Shows an interactive selection list of all currently mounted media.
  After choosing a medium, it automatically scans the drive for existing "/homebackup" folders
  and proposes them directly.

SECURITY RULE: For your protection, homebackup will NEVER create the "/homebackup" folder on the
  external drive by itself. If none exists on that drive, a security warning is shown and you will
  need to create that empty folder by hand by yourself.
  Encrypted drives (e.g. LUKS, VeraCrypt) are fully supported as long as they are
  unlocked and properly mounted before running the external command.
  Each missing file and folder is copied; nothing on the target is ever deleted or overwritten.

---

install:
  To install this binary system-wide, open a terminal in the folder of the binary file and run:
    sudo install -m 755 homebackup /usr/local/bin/homebackup
  Afterwards you can call "homebackup" from anywhere.


INFOTEXT 2:

Homebackup - Backup as you need it.
Are you dealing with unstructured projects? Do you write a config file here and there and then forget about it?
You don't know how the file looked before your changes? Within days, you end up with 117 different copies of a
single file? Your whole .config stack consists of 35 files across 5 different folders, alongside software
downloaded twice in different versions?
How do you deal with all of that? I'll tell you: you won't. Just like I won't.
Have you misconfigured your project? Can't find your way back? There are dozens of versions of the files you need.
Is myway_soft.pas.old better than myway_soft.pas.very_old? Or will they both get drowned out by myway_soft.5-19.pas?
Which one is better? Which one do you actually need? Or would it be easier to flatten the whole machine because
your experiments pushed it into an unpredictable state?


Those are some of the questions. How do we answer them?
Think of your home folder as a Christmas tree with baubles hanging all over it.
Every glowing bauble is a changed file. You need to back up these baubles. Doing it once a day won't save you.
Doing it every minute would be much better. This is where homebackup helps you: it permanently collects all changed
files and copies them to safety. Run homebackup as often as you want—from every minute to every hour,
or at whatever interval suits you. Just pass the interval in minutes and keep the terminal open.

Start once:             homebackup internal
Repeat every minute:    homebackup internal 1
Repeat every 5 minutes: homebackup internal 5
Repeat every 20 min:    homebackup internal 20
Repeat every hour:      homebackup internal 60
The wait timer only starts AFTER a run finishes—so runs never overlap. Press Ctrl+C anytime to stop.
You can continue with your work during backup.


OK. Homebackup is now on your machine. Now what? You let it run for the first time.
It collects all files in your home folder and writes them to /home/<your-user>/homebackup.
/homebackup mirrors the exact same directory tree as /home/<your-user>. Every file is copied to the exact same
path it came from—the only difference is /homebackup in the copied path. Each file gets a timestamp added to its
filename, like mytextfile_2026-11-25_13-17-53-461.txt . That is why you can store an unlimited number of versions of
the same file inside a single directory.


You can exclude directories or subdirectories from processing.
By factory default (it's me), these are /home/<your-user>/homebackup and ~/.cache. And you can easily add more.

To add  /home/<your-user>/.cargo you need to create folder /home/<your-user>/homebackup/not_copy-.cargo.
That's all.
Whenever you need to, you can grab all versions of a file with a single command, compare them, and pick the right one.
Open the backup folder in a twin-panel file manager like Double Commander, Midnight Commander, or Krusader
and you can browse through 1,000 versions at a glance and compare them side by side.


Sounds good? There is even more:
Got any kind of removable disk, USB stick, or external drive? Mount it.
Create a folder named homebackup anywhere you want on this removable device.
You will have to do this by hand for security reasons. Then you can use homebackup to copy your entire
/home/<your-user>/homebackup tree to the external device. Nothing gets renamed. Nothing ever gets deleted.
Time after time, you can sync your homebackup tree onto your external drive. Do it over and over again.
New files are simply added, and nothing is ever wiped out. If you ever need a file back, inspect your backup
tree by hand, copy the file back to its original destination, and remove the timestamp from the filename.

That's all of the deal.


Tip: Standard Windows-formatted USB sticks (FAT32/exFAT) work fine for normal files, but can choke on
weird Linux filenames (like backslashes). For zero trouble, format your backup drive as Linux ext4 if possible.


OK. Got it? That's all. Never lose a file again.


Notice: Homebackup is for Linux only. To install, just copy this binary into any folder, move your terminal
to that folder, and enter:        sudo install -m 755 homebackup /usr/local/bin/homebackup
To call, just enter "homebackup help" into the terminal.


Running homebackup for the first time will take a while, since everything on disk has to be copied once.
On all later runs, only new or changed files are copied—which takes just seconds.


I wish to thank Google Gemini for the help. Gemini made this possible in one afternoon of combined work.
On my own, I would have needed a week for this and wouldn't have had the time to do it.


This software is compiled with Free Pascal. Total experience from the 80s to the 20s.

Thank You.
