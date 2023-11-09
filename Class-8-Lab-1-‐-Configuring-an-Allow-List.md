# Task 1: Block SSH Connection Using Iptables

## Step 1

* Log in to the Debian VM and switch to the root user with the command su –.
* Then, make sure the SSH service is running using the command service ssh status.
* You should see a message in green saying active (running).
* If you see inactive (dead) with no colored lines, run the command service ssh start to start the service.

## Step 2

* Verify that the Debian VM network adapter is set to bridge mode

## Step 3

* Using the IP address from the host Debian machine, open PuTTY and connect with SSH from the Windows host by entering the Debian IP and clicking Open.
* Verify that the SSH option is selected.

## Step 4

* In the PuTTY Security Alert window, select Yes to save the SSH key to PuTTY’s cache.

## Step 5

* When the connection is established, use the login credentials of the user johnd on the Debian VM.

## Step 6

* Switch back to the Debian VM to view the SSH connection to it.
* Note: Use the commands netstat and grep to find the connection.
* Use the netstat command with filtration to view the link as follows:
* * netstat | grep ssh.
* Verify that the IP address matches your client’s IP address.
* Troubleshooting Note: if netstat is not found, install it with apt install net-tools.
* On the right, you can see an indication of the established connection.

## Step 7

* Close PuTTY, and, on the Debian machine, block the SSH connection using iptables. 
* Try to connect again from Windows. SSH operates on port 22, so the following syntax should block it: iptables -A INPUT -p tcp --dport 22 -j DROP.
* After running the command, the client should receive a Connection timed out error from PuTTY.

## Step 8

* List the existing rules using iptables -L, and clear the INPUT rules using iptables -F INPUT (where the –F flag means flush).
* The top-most rule will be deleted after you run iptables -F INPUT.

# Task 2: Allow List a Client IP for SSH Connection

## Step 1

* Find the IP address of the Windows host; use ipconfig to find the IP address on the Windows machine.

## Step 2

* Use iptables to allow list the Windows machine for SSH. Then, reapply the previously used rule to block list all other IP addresses for SSH connection.
* The command to allow list an IP is:
* * iptables -A INPUT -p tcp --dport 22 --source <client IP> -j ACCEPT.

## Step 3

* Verify that the iptables rules were applied in the correct order, and then test the firewall by connecting your client through SSH. To do so, use iptables -L to verify that the rules were applied.
* Test the iptables configuration by connecting to SSH from your client.
* Note: The connection should be successful.