# Flightwell

**Your Mac can do far more than it shows you.** macOS is full of hidden settings
and Terminal commands that most people never hear about. Flightwell exists to
put them in your hands: it finds them, explains them in plain words and turns
them into simple switches and buttons. You don't need to know any commands, but
you can see the one behind each control if you are curious.

It is also mission control for the rest of your Mac: storage, startup items,
privacy permissions, battery, performance and network in one app. It shows
what each action will do before it runs, and files you remove go to the Trash
after a review, unless it tells you they are deleted for good.

![The Overview page, with the state of the Mac and quick controls](images/overview.png)

## [Download Flightwell](https://github.com/Jamahl/flightwell-download/releases/latest/download/Flightwell.dmg)

You need macOS 14 or later, on Apple silicon or Intel.

## Install

1. Open `Flightwell.dmg` and drag Flightwell onto Applications.
2. Open Flightwell from your Applications folder. macOS will say it cannot
   check the app. Click **Done**, not Move to Trash.
3. Open **System Settings › Privacy & Security**, scroll down to **Security**
   and click **Open Anyway** next to the message about Flightwell. Confirm, and
   enter your Mac password if macOS asks for it.

You do this once for each version you install.

**Why the warning?** Apple has not reviewed this app, because that needs a paid
Apple membership. Only continue if you trust where you got it.
[Apple explains the warning here](https://support.apple.com/en-us/102445).

**No Open Anyway button?** It is there for about an hour after you try to open
the app. Open Flightwell again, then go back to Settings. On a work or school
Mac, your IT team may have switched this off.

## A look inside

**Your Mac, live** is the inside of your Mac, moving with what it is doing right
now. Every tower, light and streak follows a real reading.

![A glowing see-through Mac with towers for the processor cores](images/live-mac.png)

**Performance** names the app that slows your Mac down, and since when.

![Performance, with one app taking over the processor](images/performance.png)

**Network** follows your connection to the internet, shows where it breaks and
what to try first.

![Network, with the trouble marked between the router and the internet](images/network.png)

**Privacy Map** shows which apps can see, hear and read what is on your Mac.

![Privacy Map, with apps in rooms such as Camera and Microphone](images/privacy-map.png)

**Disk Map** shows what fills your disk.

![Disk Map, with folders drawn as coloured blocks by size](images/disk-map.png)

**Cleanup** explains what it found, and you review every file before it goes.

![Cleanup, with caches, logs and crash reports ticked for review](images/cleanup.png)

**Battery & Cooling** compares your battery with the day it was new.

![Battery & Cooling, with the charge, wear and temperature](images/battery.png)

**Startup Items** shows what starts by itself, and points out what looks unusual.

![Startup Items, with one unusual item highlighted](images/startup-items.png)

**Hidden controls** put settings most people never see one click away, in light
or dark. You can also show the Terminal command behind each one.

![Power & Sleep in light mode, with the command under each control](images/power.png)

The names, files and readings in these pictures are made up.

## Permissions

Flightwell works without most of these. macOS asks when you use something that
needs one, and you can say no.

| Permission | What it is for |
| --- | --- |
| Full Disk Access (recommended) | Lets scans see everything, and shows which apps have which permissions. Switch it on under System Settings › Privacy & Security › Full Disk Access, then quit Flightwell and open it again. |
| Desktop, Documents, Downloads, other disks | Measures and finds files there when you start a scan. |
| Data from other apps, App Management | Measures caches, and uninstalls the apps you pick. |
| Control of other apps, such as Finder | Does what you click, such as switching dark mode. |
| Location | Only shows Wi-Fi names, which macOS counts as location. |
| Local network | Tests the connection to your router. |
| Notifications, running in the background | Only if you switch on Flightwell Watch. |

Some settings need an administrator's password. macOS asks for it in its own
window, and Flightwell never sees it. After that you can make more changes for
up to 5 minutes without typing it again. Click **Unlocked** at the top to end
that sooner.

To use Touch ID instead, run **Use Touch ID for admin commands** on the Privacy
& Sharing page. It opens Terminal, because macOS does not let Flightwell change
that setting itself. It then also works for `sudo` commands in Terminal.

## Remove

Switch off Flightwell Watch if you use it, quit Flightwell, then drag it from
Applications to the Trash. Settings you changed stay as they are. To take them
back first, use Activity & Undo in Flightwell.
