# Task 1: Setting a Binary with SUID

## Step 1

* Open terminal

## Step 2

    touch Desktop/secret.txt
    ls Desktop

## Step 3

    cp /etc/shadow Desktop/secret.txt

## Step 4

    cat Desktop/secret.txt

## Step 5

     ls -l /etc/ | grep shadow

## Step 6

    su -

## Step 7

    ls -l /usr/bin | grep -w “cp”

## Step 8

    chmod u+s /usr/bin/cp

## Step 9

    exit

## Step 10

    cp /etc/shadow Desktop/secret.txt

## Step 11

    chmod 755 /usr/bin/cp

## Step 12

* When root configures SUID on a binary that can potentially access sensitive information
(as in this lab), it is considered a major vulnerability. Regular users may view or even
manipulate data in the system.

# Task 2: Sudo

## Step 1

    su -

## Step 2

    apt update

## Step 3

    apt install sudo -y

## Step 4

    visudo

## Step 5

    <user> ALL=(ALL:ALL) ALL

## Step 6

    exit
    sudo cat /etc/shadow