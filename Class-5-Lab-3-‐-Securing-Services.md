# Task 1: SSH Hardening

## Step 1

* Follow the Installing Guest Additions section in the Windows 10 installation guide to install guest additions in your Windows VM.

## Step 2

* Make sure the NIC in both the Debian and Windows machines is set to Bridged Adapter.
* Note: If you are unable to receive an IP from DHCP, please switch from Bridged Adapter to NAT Network.

## Step 3

* Open the terminal in Debian and use the su –

## Step 4

    service ssh start
    service ssh status

## Step 5

* Copy the provided putty.exe file to the Windows machine

## Step 6

* Check the IP address in your Debian machine using the ip a command.

## Step 7

* In the Windows machine, double-click putty to start it. Insert Debian’s IP address on port 22 and click Open to open a connection via SSH

## Step 8

*  Click Yes in the Security Alert window.

## Step 9

* Provide the name and password of your Debian user and verify the connection is established.

## Step 10

* Close the SSH connection

## Step 11

* In the Debian machine, use the command sudo nano /etc/ssh/sshd_config to open the service’s configuration file

## Step 12

* Use ctrl + w to search for the word port. Uncomment it and change the number to 4567. This will change the connection port to the service. Save and exit the file.

## Step 13

* Use the command service ssh restart and then service ssh status to verify the service is active on port 4567.

## Step 14

* Open putty again and connect this time to port 4567

## Step 15

* Click Yes in the alert window

## Step 16

* Provide your username but then insert an incorrect password six times and note the error message

## Step 17

* In the Debian machine, use the command nano /etc/ssh/sshd_config to open the service’s configuration file.

## Step 18

* Use ctrl + w to search for the word MaxAuthTries. Uncomment it and change the number to 3. This will change the number of permitted login attempts. Save and exit the file

## Step 19

* Use the command service ssh restart and then service ssh status to verify the service is active.

## Step 20

* Connect again to the SSH service via putty and verify the login failure count was updated

## Step 21

* Type nano /etc/ssh/sshd_config and change the port number to 22 with a hashtag to have the default value. Important: Read the blue text

# Task 2: WinSCP Obfuscation

## Step 1

* Copy the WinSCP installation file to your Windows machine and double-click it

## Step 2

* Click Install for me only

## Step 3

* Click Accept for the license agreement

## Step 4

* For the setup type, choose Typical installation and click Next

## Step 5

* In the initial user settings, select Commander and click Next

## Step 6

* After Ready to Install, click Install

## Step 7

* Uncheck the Open Getting started page and click Finish

## Step 8

* WinSCP will open

## Step 9

* Use the command service vsftpd start to start the FTP server and then use service vsftpd status to verify the service is active

## Step 10

* In the WinSCP host name, enter the IP address of the Debian machine and then enter your username and password. The port will be 21 for FTP. Click Login.

## Step 11

*  In the Debian VM, use the command nano /etc/vsftpd.conf to open the service’s configuration file

## Step 12

* Use ctrl + w to search for listen=NO and add a line under listen_port=222. Save and exit the file

## Step 13

* Use the command service vsftpd restart to restart the vsftpd service and verify it is running using the service vsftpd status command. If it fails, stop the service and start it again

## Step 14

* Establish a new connection via WinSCP on port 222

## Step 15

* Remove Listen_port=222 to set vsftpd back to the default.
* Important: Read the blue text

# Task 3: Samba Hardening

## Step 1

* In the Debian VM, use the command nano /etc/ samba/smb.conf to open the service’s configuration file

## Step 2

* At the bottom of the file, change the guest ok option to no. This will prevent anyone from connecting to the share without providing credentials. Save and exit the file. 

## Step 3

* Use the command service smbd start and then service smbd status to verify the service is active.

## Step 4

* Open File Explorer in your Windows machine and try to access the Files share again via \\[Debian IP]\Files. In the window that appears requesting credentials, enter the required data and click OK

## Step 5

* Right-click in the share and create a new folder named Hello.
* Note: You can write inside the share

## Step 6

* In the Debian machine, open smb’s configuration file again using the nano /etc/ samba/smb.conf command. Go to the bottom of the page and change read only to yes. Save and exit the file

## Step 7

* Use the command service smbd restart and then service smbd status to verify the service is active.

## Step 8

* Try again to create a folder in the share from File Explorer. Note the alert indicating you need permission to perform this action