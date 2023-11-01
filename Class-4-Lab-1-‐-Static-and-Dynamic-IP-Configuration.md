## Step 1

    Open terminal
    su -

## Step 2

    ip address

## Step 3

    ip route

## Step 4

    touch /etc/network/interfaces.d/enp0s3

## Step 5

    nano /etc/network/interfaces.d/enp0s3

## Step 6

    auto [Nic name]
    iface [NIC name] inet static
    address [another IP address from the same subnet]
    netmask 255.255.255.0
    gateway [the default gateway]


## Step 7

    Ctrl + o
    enter
    Ctrl + x

## Step 8

    /etc/init.d/networking stop

## Step 9

    /etc/init.d/network-manager restart

## Step 10

    /etc/init.d/networking start

## Step 11

     ip address

## Step 12

    ping 8.8.8.8 t
    Ctrl + c to stop pomg

## Step 13

    rm /etc/network/interfaces.d/enp0s3

## Step 14

    Repeat Steps 8–10
    systemctl reboot

## Step 15

    ping 8.8.8.8

