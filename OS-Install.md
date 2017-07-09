# OS Install:

## Elementary OS:
![](https://github.com/lbundg/staff2know/blob/master/pic/elementary.png)


[install guide from Elementary](https://elementary.io/docs/installation#creating-an-installation-medium) did not work for me.

## from Windows to UEFI

### make USB bootable

You need:
* Hardware
  * Laptop
  * USBStick with at least 4 GB.
    * USB 3.0 would be good
* Software
   * Download the tool [rufus](http://rufus.akeo.ie/).
   * Download the [Elementary OS ISO](https://elementary.io/). 
     (just select custom and type "0".)

To do:
* Start rufus and select the ISO file. after this you choose the dd option in the dropdown next to the ISO.

* when USBStick is bootable, stick it to the notebook and start the BIOS Menu. (F11 or del or ESC or F2)
* leaf UEFI mode enabled, disable fast boot and securboot. change the bootpriority to boot from USB fist.
* save and restart

* select your language and your keyboard interface  i thinh that if everthing for now so boot Elementary OS.

* when booted the install window should pop up automatically. 
* follow te Install guide, its simple 
* i recommend to encrypt the drive with LUKS 
## NEVER FORGET YOUR LUKS PASSWORD!!! 