
**Warning**  
See the [Remove OPAL](https://github.com/Drive-Trust-Alliance/sedutil/wiki/Remove-OPAL) page for instructions on returning the drive to a non-OPAL managed state.  If you just want to turn off the locking and PBA see the steps at the end of this page.

 

Download the host program for [Windows](https://github.com/Drive-Trust-Alliance/exec/blob/master/sedutil_WIN.zip?raw=true) or [Linux](https://github.com/Drive-Trust-Alliance/exec/blob/master/sedutil_LINUX.tgz?raw=true)

Download the PBA for a [BIOS](https://github.com/Drive-Trust-Alliance/exec/blob/master/LINUXPBARelease.img.gz?raw=true) or [64bit UEFI](https://github.com/Drive-Trust-Alliance/exec/blob/master/UEFI64_Release.img.gz?raw=true) machine (UEFI support currently requires that Secure Boot be turned off.)

 

**Optional but highly recommended:**

[Test the PBA on your machine](../wiki/Test-the-PBA)

[Prepare and test the rescue image](../wiki/Test-the-Rescue-system)

**Determine the drive device file:**

You can often scan and detect the drives using `sedutil-cli --scan`.

- on Windows <drive> is \\.\PhysicalDrive?, such as \\.\PhysicalDrive1, but the number may differ depending on how many storage devices you have on your system.
- on Linux and on the sedutil Rescue image it is something like /dev/sd? or /dev/nvme? - often /dev/sda or /dev/nvme0n1, but this may differ as well just like on Windows.

**Set up the Drive:**

Make sure to reuse this password for the subsequent steps and try to remember it, you will need it later to unlock your data.

    sedutil-cli  --initialsetup <password> <drive>

If the drive is a boot drive you need to set up PBA on it to be able to boot your OS:

Extract the PBA image file using gunzip, Windows users may use 7-zip for this.

    sedutil-cli --loadPBAimage <password> <pbafilename>  <drive>
    sedutil-cli --setMBREnable on <password> <drive>

**Enable locking:**

    sedutil-cli --enableLockingRange 0 <password> <drive>

And that's it.

The drive will be unlocked until the next reboot, you can power off the computer to lock the drive. 
Power the computer back on. The PBA should ask for your password, unlock the drive and chain-load the real OS previously installed on the drive you booted from.

**If you ever want to turn off Locking and the PBA:**

    sedutil-cli --disableLockingRange 0 <password> <drive>  
    sedutil-cli --setMBREnable off <password> <drive>

You can still re-enable locking and the PBA later using this command sequence:

    sedutil-cli --enableLockingRange 0 <password> <drive>    
    sedutil-cli --setMBRDone on <password> <drive>  
    sedutil-cli –-setMBREnable on <password> <drive>