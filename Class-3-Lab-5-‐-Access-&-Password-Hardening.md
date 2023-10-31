# Task 1

    nano /etc/pam.d/common-password
    F6
    pam_pwquality 
    minlen=8 minclass=4 reject_username

# Task 2

    sudo passwd sysadmin
    12345678

# Task 3

    su sysadmin a
    12345678
    passwd
    12345

# Task 4

    exit
    nano /etc/pam.d/common-password
    F6
    pam_unix.so
    remember=3 

# Task 5

    su sysadmin
    passwd
    sysadmin1234A!

# Task 6

    echo "sysadmin" > /etc/ssh/sshd.allow.

# Task 7

    exit
    echo "auth required pam_listfile.so item=user sense=allow file=/etc/ssh/sshd.allow onerr=fail" >> /etc/pam.d/sshd
    sudo service ssh restart

# Task 8

    ssh bryan@127.0.0.1
    pasta123

# Task 9

    ssh sysadmin@127.0.0.1
    12345678
