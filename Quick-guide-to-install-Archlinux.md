Download the archlinux iso and dd it into your flash drive

    dd if=archlinux...iso of=/dev/sdb bs=1M

Use the usb drive to boot your target machine

connect to internet in the live OS. You may need dhcpcd or wifi-menu

    dhcpcd eno1
    wifi-menu

Create a DOS partition table with one primary partition

    fdisk /dev/sda

format the partition to xfs

    mkfs.xfs /dev/sda1

mount xfs to /mnt

    mount /dev/sda1 /mnt

install packages to /mnt

    pacstrap /mnt linux xfsprogs
    pacstrap /mnt base base-devel grub intel-ucode openssh vim bash-completion
    pacstrap /mnt tig rsync wget curl colordiff bc dmidecode lsof tree time
    pacstrap /mnt vim-minibufexpl vim-nerdtree vim-supertab vim-tagbar
    pacstrap /mnt efibootmgr

maybe more packages if you need wifi/gnome on the new OS

    pacstrap /mnt wifi-menu dialog
    pacstrap /mnt gnome gdm

prepare fstab

    genfstab -pU /mnt > /mnt/etc/fstab

now work in the chroot env

    arch-chroot /mnt

Execute this in the chroot environment:

    ln -s /usr/bin/vim /usr/bin/vi
    passwd                            # create root password
    vi /etc/hostname                  # edit hostname (optional)
    echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
    locale-gen
    echo "LANG=en_US.UTF-8" > /etc/locale.conf
    systemctl enable sshd systemd-timesyncd
    ln -sf /usr/share/zoneinfo/America/Chicago /etc/localtime

Now install grub to the disk (mbr)

    grub-install /dev/sda
    grub-mkconfig >/boot/grub/grub.cfg

Exit the chroot environment with ctrl + D or

    exit

unmount the partition

    umount /mnt


Installation complete. You can now reboot and install more packages in the new OS.