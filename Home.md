# Disk Encryption with LUKS

This page describes encrypting a disk with LUKS and performing automated unlocking bound to the network.

## Provisioning

1. Generate a random encryption key:

        # dd if=/dev/urandom bs=32 count=1 \
            | petera anchor.pem encrypt petera.me.com > unlock.key

2. Encrypt the disk:

        # petera anchor.pem decrypt petera.me.com < unlock.key \
            | cryptsetup -d - luksFormat /dev/sda1

3. Unlock the disk:

        # petera anchor.pem decrypt petera.me.com < unlock.key \
            | cryptsetup -d - open /dev/sda1 foo

4. Create a filesystem:

        # mkfs.btrfs /dev/mapper/foo

5. Lock the disk:

        # cryptsetup close foo

## Mounting

1. Unlock the disk:

        # petera anchor.pem decrypt petera.me.com < unlock.key \
            | cryptsetup -d - open /dev/sda1 foo

2. Mount the filesystem:

        # mount /dev/mapper/foo /mnt/foo

## Unmounting

1. Unmount the filesystem:

        # umount /mnt/foo

2. Lock the disk:

        # cryptsetup close foo

