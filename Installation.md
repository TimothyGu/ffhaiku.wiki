# Installing Haiku

Installing Haiku is fairly easy with its installer, but there are more than a few gotchas I need to record down before I forget.

## Installing

1.  Download image

    ```sh
    wget -O current-anyboot.zip http://download.haiku-os.org/nightly-images/x86_gcc2_hybrid/current-anyboot
    # or
    curl -L -o current-anyboot.zip http://download.haiku-os.org/nightly-images/x86_gcc2_hybrid/current-anyboot
    # or (yes, I'm greedy)
    aria2c -o current-anyboot.zip -s 100 -j 100 -x 16 http://download.haiku-os.org/nightly-images/x86_gcc2_hybrid/current-anyboot

    unzip current-anyboot.zip && rm current-anyboot.zip
    ```

2.  Create bigger image:

    ```sh
    qemu-img create -f qcow2 haiku-new.img 9G
    ```

3.  Boot (3 CPUs, 2 GiB RAM):

    ```sh
    kvm -m 2G -smp 3 -hda haiku-new.img -cdrom haiku-nightly-anyboot.image -boot d
    ```

4.  Click "installer"

5.  Set up partitions

6.  Click qemu harddisk then disk → initialize → Intel partition map

7.  Right click "*(empty)*" → create → Be file system & CHECK ACTIVE PARTITION → continue

8.  Right click "(Be file system)" → format → BFS → continue

9. Close DiskSetup

10. Choose the only choice in "onto"

11. Continue

12. When the installer is done, REBOOT.
 
13. Now, when the old installer window pops up again after the reboot process, close the VM.

14. Run the VM:

    ```sh
    kvm -m 2G -smp 3 -hda haiku-new.img
    ```

15. Profit.

## Initial Setup

```sh
#!/bin/sh

pkgman update
pkgman install git rsync vim
```

**TODO:** put this in a branch in the repo