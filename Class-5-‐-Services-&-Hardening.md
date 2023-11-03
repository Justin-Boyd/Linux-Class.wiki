# Common Services and Protocols

## Linux Services

* iptables
* named
* sendmail
* ntpd

## Common Protocols

* SSH (Secure Shell) is a cryptographically secure network protocol that operates on port 22.
* FTP (File Transfer Protocol) transfers files over the network. It operates on ports 21 and 20 with default credentials.
* Samba allows computers to communicate within the local network via the Server Message Block (SMB) protocol. This protocol operates on ports 137–139 and 445.

# SSH and SCP

## SSH Remote Connection

* SSH connection is established from the CLI or third-party applications, such as PuTTY.
* One side is a client, and the other side is an SSH server.
* SSH daemon constantly listens to the port and waits for connection requests.

### SSH Connection

1. Syntax   - SSH <ip address> [options]
2. Answer   - “Are you sure you want to continue connecting (yes/no)?
3. Password - Enter a password to connect
4. Shell    - A shell appears.

## Secure Copy Protocol (SCP)

* SCP securely transfers files between remote or local stations.
* Like SSH, it provides an authentication level.
* Transfers can be controlled using flags that set parameters, such as bandwidth, cypher, and port.
* SCP is installed on Linux distributions by default and is known for its simplicity and security.

## Secure Copy Protocol Flags

* -P <port> -  Specifies the remote connection port
* -p  -  Sends original modification details such as date created, access time, etc.
* -r  -  Copies the entire directory (recursive)
* -v  -  Used in debugging mode to observe the connection details between SCP and SSH
* -S (program)  -  Invokes a third-party program for the connection
* -l  -  Bandwidth limitation

## Secure Copy Protocol Example

* Transfer files to a remote location (such as to the johnd folder):
* * scp file.txt root@10.10.10.12:/home/johnd

* Copy a remote file to a local system using the scp command:
* * scp root@10.10.10.12:/home/johnd/file.txt /root

# FTP

## FTP Installation

1. Install - apt-get install vsftpd
2. Service - service vsftpd start
3. User - Users are from the local OS.
4. Connect - Connection is over the internet or CLI.

## File Sharing

* Files can be shared by using the FTP protocol.
* Files are stored in a single station and publicly shared.
* A default FTP installation is not secure, because the traffic is not encrypted.

## FTP Commands

* append: To append a file
* bye: Terminate connection
* cd: Change directory
* cdup: Go to parent directory
* close: End session
* delete: Delete a file
* get: Receive a file
* There are many more commands and flags for advanced FTP usage.

## vsftpd

* There are two sides of FTP: client and server.
* The server runs the FTP daemon and contains the information.
* The configurations are set from a server that hosts the FTP server.
* To install the FTP server, run apt install vsftpd

# Samba

## Samba Installation

* Samba is a tool used for file sharing among workstations via the SMB protocol.
* Samba installation requires additional configuration.
* When you set up a Samba server, it is recommended to have a fixed IP address.

## smb.conf

* Specify the work environment (workgroup or domain) for the Samba server to be recognized.
* Set the sharing of the folder name and path, set reading permissions, and specify if a guest connection is permitted.
* Restart Samba to apply the changes. 

## SMB vs NFS

* SMB
* * Supports Windows
* * More complex than NFS
* * Meant for multiple users
* * Resources can be managed from other resources

* NFS
* * Supports some Windows versions
* * Fast and easy to set up
* * Meant for downloading documents only
* * Can be run from a single machine

# Hardening

## SSH Hardening

1. Back up the configuration file.
2. Edit the configuration file.
3. Disable root login.
4. Allow list.
5. Change the default ports.
6. Set the certificate.
7. Configure Fail2Ban.
8. Audit connections.

## FTP Hardening

* Set a strong password policy.
* Disable anonymous connection.
* Set disk quotas.
* Set log on restrictions at specific times.
* Because FTP has unique vulnerabilities, various hardening measures are required.

## Sambe Hardening

* Allow list host access segment.
* Turn off the option to save the password.
* Don’t publish it to the world.
* Keep only the relevant SMB version

# Bash Scripting

## Why Use Bash?

* Having multiple commands in a file simplifies their execution.
* Bash scripting includes system commands.
* The file extension is .sh.
* It can be used to automate tasks.
* The first line is the path, so every script starts with #!/bin/bash

## Bash

* Executed with the combination of ./<filename>
* New .sh files must have execute (x) permission.
* Create and edit scripts in text editors.
* Color-coded commands

## Variables & Arguments

* $   -  Variable
* #   -  Comment
* “”  -  Text
* $!  -  Complete the last command

## Automation

    #!/bin/bash
    service apache2 start
    echo “You can start using Apache”



* When writing Bash scripts, you can print the output for debugging purposes.

## sed

    johnd@Debian:/# sed ‘s/words/replaces/’ filename



* The sed command typically is used to replace words.
* The command runs a search and deletes and replaces words.
* The command can be useful when scripting.
* Flags are added after specified words.
* After the command executes, it is displayed on the terminal window as an output.