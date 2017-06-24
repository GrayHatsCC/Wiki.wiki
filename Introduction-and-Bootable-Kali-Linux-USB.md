## Purpose
The purpose of this exercise is to get immediate exposure to Linux while creating a useful tool. Please bring the the bootable USB to each meeting. This way if there are not sufficient desktops available. People can just boot of their USBs and have Kali running on their laptop instead (always bring your laptop). Alternatively you could use a VM...

**If you're going to be creating a bootable USB right now. You should probably download the ISO, it can take a while. Remember to verify the hash once it's done downloading. See the integrity check section.** 
https://www.kali.org/downloads/

## More info
The USB, Once it has Kali Linux burned onto it, will act as a portable hard drive. Plug it into any computer and enter into bios and select to boot of the USB instead of the current hard drive. You may have to change the boot order around (remember to change it back). When you boot into the USB if you try to save something it will be saved in RAM and not on the hard drive. You will need to enable persistence to actually store something on the USB. (https://docs.kali.org/kali-dojo/03-kali-linux-usb-persistence-encryption)

## Action
And so we begin...

### Steps
1. Download Kali ISO image
2. Check hash
3. Insert USB into computer and find drive label
4. check drive label
5. Check drive label again
6. If you write to the wrong drive you could nuke your OS
7. Write to the drive
8. Test