# Setting Up for FATE

```sh
fate_img=FATE.img
```

## Getting the Samples

You might already have the FATE samples available locally, but because the Haiku NTFS support is less than ideal it's recommended that you simply download it again.

1. Create disk for FATE.

   ```sh
   # Right now this disk only takes < 1G. This might change in
   # the future as the sample directory gets bigger, hence `1.5G`.
   # qcow2 uses lazy allocation (or whatever it's called).
   qemu-img create -f qcow2 $fate_img 1.5G
   ```

2. Boot the VM

   ```sh
   kvm -m $mem -smp $cores -hda $img -hdb $fate_img
   ```

3. Menu → Applications → DriveSetup

4. Locate `/dev/disk/ata/0/slave/raw`, then disk → initialize → Intel partition map → continue

5. Right click "*(empty)*" → create → Be file system & CHECK ACTIVE PARTITION → continue

6. Right click "(Be file system)" → format → BFS → continue

7. Change Name to `FATE` → continue

8. Main menu → mount → settings

9. Check "All BeOS disks" for "Disk mounting during boot"

10. Reboot

11. Start a terminal: menu → applications → terminal

12. Execute the provided script:

    ```sh
    curl https://raw.githubusercontent.com/TimothyGu/ffhaiku/setup/setup.sh | sh -
    ```

## Setting Up

