# Task 1

* Create a new Ubuntu VM

# Task 2

## Step 1

    su -

## Step 2

    apt update

## Step 3

    apt install ssh -y

## Step 4

    service ssh start
    service ssh status

# Task 3

## Step 1

* Click Devices in the VM menu, select Network, and click Network Settings… to open the network configuration window

## Step 2

* Select the Bridged Adapter option and click OK.
* Note: If the Bridged Adapter causes issues, try NAT.

## Step 3

* Use the command ip a to verify the IP address of your local machines. Verify the Debian/Ubuntu machines received an appropriate IP address on the local network.

# Task 4

## Step 1

    echo "test text" > testFile 

## Step 2

    scp testFile <user>@<ip address>:~/

## Step 3

    ls