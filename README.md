# Flightwell

Mission control for your Mac. Flightwell shows hidden macOS settings, storage,
startup items, privacy permissions, battery and network in one app. It shows
what each action will do before it runs, and files you remove go to the Trash
after a review, unless it tells you they are deleted for good.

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
window, and Flightwell never sees it.

## Remove

Switch off Flightwell Watch if you use it, quit Flightwell, then drag it from
Applications to the Trash. Settings you changed stay as they are. To take them
back first, use Activity & Undo in Flightwell.
