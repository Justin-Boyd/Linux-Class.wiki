# Task 1 - Taking a Snapshot

    Open VM
    Click on Machine in the toolbar
    Click on Take Snapshot
    Name Snapshot something identifiable

# Task 2 - Reviewing Repository Types

## Step 1

    Open terminal
    su -

## Step 2

    nano /etc/apt/sources.list

## Step 3

    [Index of /debian](https://deb.debian.org/debian/)

## Step 4

    The packet currently in Debian 12.2 is bookworm

## Step 5

    Go back to nano and close

# Task 3 - Updating and Adding a Repository

    Adding Kali Linux applications

## Step 1

    apt update

## Step 2

    nano /etc/apt/sources.list

## Step 3

    deb http://http.kali.org/kali kali-rolling main contrib non-free
    Save and Close Nano

## Step 4

    apt update

## Step 5

    cd back to root home directory
    DO NOT RUN apt upgrade

## Step 6

    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recvkeys ED444FF07D8D0BF6

## Step 7

    apt update

# Task 4 - Revert to the Snapshot

    Power off VM and check the box to restore current Snapshot