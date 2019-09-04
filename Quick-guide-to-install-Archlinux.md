Create a DOS partition table with one primary partition

    fdisk /dev/sda

format the partition to xfs

    mkfs.xfs /dev/sda1

mount xfs to /mnt

    mount /dev/sda1 /mnt

install packages to /mnt

    pacstrap /mnt base base-devel grub intel-ucode openssh vim bash-completion tree time
    pacstrap /mnt tig rsync wget curl colordiff bc dmidecode lsof
    pacstrap /mnt vim-minibufexpl vim-nerdtree vim-supertab vim-tagbar

prepare fstab

    genfstab -pU /mnt > /mnt/etc/fstab

now work in the chroot env

    arch-chroot /mnt

Execute this in the chroot environment:

    pacman -R --noconfirm vi
    ln -s /usr/bin/vim /usr/bin/vi
    passwd                            # create root password
    vi /etc/hostname                  # edit hostname (optional)
    echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
    locale-gen
    echo "LANG=en_US.UTF-8" > /etc/locale.conf
    systemctl enable sshd systemd-timesyncd
    ln -sf /usr/share/zoneinfo/America/Chicago /etc/localtime

Now install grub to the disk

    grub-install /dev/sda
    grub-mkconfig >/boot/grub/grub.cfg

basic install complete. You can now reboot.