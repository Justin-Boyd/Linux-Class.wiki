# Task 1

## Step 1

    su -

## Step 2

    apt install samba -y

## Step 3

    no

## Step 4

    nano /etc/samba/smb.conf

## Step 5

    Scroll to the end of the file and add the following information:
    [Files]: The name of the share
    comment = my files: Brief comment describing the share
    path = /home/<your user>: Absolute path to the share
    browsable = yes: If users can browse to the share
    read only = no: If users can write to the share
    guest ok = yes: If guests can access the share
    Save and exit the file.

## Step 6

    smbpasswd -a <user>

## Step 7

    service smbd restart
    service smbd status

# Task 2

## Step 1

* Open your Windows VM settings by right-clicking the VM and selecting Settings…

## Step 2

* In the settings window, navigate to Network and ensure the adapter is set to Bridged Adapter

## Step 3

* In your Debian machine, use the command ip a to check its IP address.

## Step 4

* Open the CMD in the Windows machine.

## Step 5

* Use the command ping <Debian IP> to verify both machines can communicate

## Step 6

* Open the File Explorer in Windows and insert the path to the Debian’s shared file as follows: \\<IP>\Files

# Task 3

## Step 1

    apt install ftp -y

## Step 2

    apt install vsftpd -y

## Step 3

    nano /etc/vsftpd.conf

## Step 4

    Search for write_enable=YES and uncomment

## Step 5

    Search for hroot_local_user=YES and uncomment

## Step 6

    Add allow_writeable_chroot=YES to the end of the file

## Step 7

    chmod a+w /home/<your user>
    ls -l /home/

## Step 8

    service vsftpd restart
    service vsftpd status

# Task 4

## Step 1

* In the Windows machine, open the CMD.

## Step 2

    echo "Hello World" > ftpTransfer.txt

## Step 3

    dir

## Step 4

    ftp <Debian IP>

## Step 5

    put ftpTransfer.txt

## Step 6

    On Debian machine run ls -l /home/[user]