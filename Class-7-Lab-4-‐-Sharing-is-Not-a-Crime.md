# Step 1

    sudo apt update.

# Step 2

    sudo apt install samba

# Step 3

    sudo nano /etc/samba/smb.conf

    Add:
    [YorkShare]
    path = /opt/smb_share
    browsable = yes
    read only = yes
    guest ok = yes

# Step 4

    sudo smbpasswd -a harry
    Password = 123123

# Step 5

    sudo service smbd restart

# Step 6

    sudo apt update

# Step 7

    sudo apt install smbclient

# Step 8

    smbclient -L \\\\[IP address] -U %

# Step 9

    smbclient \\\\[IP address]\\YorkShare -U harry%123123

# Step 10

    get success.txt /home/student/success.txt