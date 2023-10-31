# Task: Modify Password Length and Create and Modify New Users

## Step 1

    su -

## Step 2

    nano /etc/pam.d/common-password

## Step 3

    password [success=1 default=ignore] pam_unix.so obscure sha512 and append minlen=8

## Step 4

    Ctrl + o
    enter
    ctrl + x

## Step 5

    /etc/skel

## Step 6

    mkdir /etc/skel/template

## Step 7

    adduser jane

## Step 8

    su - jane

## Step 9

    passwd
    123

## Step 10

    exit

## Step 11

    nano /etc/passwd

## Step 12

    <name>:X:<UID>:<GID>:,,,:/home/<name>:/bin/bash
    Ctrl + o
    enter
    ctrl + x

## Step 13

    passwd test

## Step 14

    pwck