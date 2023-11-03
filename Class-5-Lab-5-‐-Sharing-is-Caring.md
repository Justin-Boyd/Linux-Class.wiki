# Task 1

    ssh nicolas@avalanche-drp

# Task 2

    groups

# Task 3

    find [PATH] –group [GROUP]
    find /home/nicolas -group admins
    find /home -group admins

# Task 4

    cat /etc/ssh/sshd_config

# Task 5

    cat /etc/ssh/sshd_config | grep StrictModes

# Task 6

    ls -la /home/admin

# Task 7

    mkdir /home/admin/.ssh

# Task 8

    exit
    ssh-keygen

# Task 9

    scp .ssh/id_rsa.pub nicolas@avalanche-drp:/home/admin/.ssh/authorized_keys

# Task 10

    ssh admin@avalanche-drp