# Task 1 - Library Installation

## Step 1

* Make sure your VM's adapter is set to Bridged Adapter

## Step 2

    dhclient -r

## Step 3

    dhclient

## Step 4

    su -

## Step 5

    apt update

## Step 6

    apt install cracklib-runtime -y

## Step 7

    apt install libpam-pwquality -y

# Task 2 - Password Complexity

## Step 1

    nano /etc/pam.d/common-password

## Step 2

* Press Ctrl + w to search for "pam_pwquality" to find the correct line

## Step 3

* After the value "retry=3", add the following information:
* * minlen=8 ucredit=4 lcredit=4 dcredit=3 reject_username
* * minlen – minimum character length
* * lcredit – maximum amount of lowercase characters
* * ucredit – maximum amount of uppercase characters
* * dcredit – maximum amount of digits
* * reject_username – prevents users from using their names as passwords
* Save and exit the file.

## Step 4

    reboot

## Step 5

    su -

## Step 6

* Use the command adduser [name] to try to add a user with password Aa123456
* Press Ctrl + z to terminate the user creation process
* Note: Root users can still create users with password violations even after they receive a message that the password does not comply with PAM requirements.

## Step 7

    deluser [user]

## Step 8

* Try to create the same user again but this time with the password AAAAaaaa123 and note that this time the password was accepted.

# Task 3 - Disable Reuse of the 10 Oldest Passwords

## Step 1

    nano /etc/pam.d/common-password

## Step 2

* Press Ctrl + w to search for "pam_unix.so" to find the correct line.

## Step 3

* At the end of the line, add remember=10. Then save and exit the file.

## Step 4

    deluser [user]

## Step 5

    adduser [user] to add a user with the password ASDFzxcv123

## Step 6

     su – [user]

## Step 7

     passwd to change the user’s password to POIUqwer12

## Step 8

     passwd to try to change the user's password to ASDFzxcv123

## Step 9

    exit

## Step 10

     cat /etc/security/opasswd 

# Task 4 - Restrict PAM SSH Authentication

## Step 1

    apt install ssh

## Step 2

    echo "[user]" > /etc/ssh/sshd.allow

## Step 3

    nano /etc/pam.d/sshd

## Step 4

* Under @include common-auth add the following line: auth required pam_listfile.so item=user sense=allow file=/etc/ssh/sshd.allow onerr=fail
* Save and exit the file.

## Step 5

    service ssh start

## Step 6

    ip a to check the IP address of the VM

## Step 7

* Run the Windows 10 VM that you worked with in the Services & Hardening module and make sure its adapter is set to Bridged Adapter. The VM should include the Putty software

## Step 8

* Start Putty and specify the IP address to open an SSH connection to the Debian VM.
* Note: In the Services & Hardening module you changed the connection port.
* If port 22 does not work, use 4567.

## Step 9

* Try to connect with a user that is not listed in the sshd.allow file, and note that access is denied

## Step 10

* Now try to open a connection again with the user listed in the sshd.allow file, and note that access is granted. 