# Task 1 - Password-Protect Your Bootloader

## Step 1

* Create Snapshot

## Step 2

* Start Debian VM and press C aas soon as the splash screen appears

## Step 3

    cat /etc/shadow

## Step 4

    Esc
    Enter
    Login

## Step 5

    su -

## Step 6

    grub-mkpasswd-pbkdf2

## Step 7

* Copy the password as follows: select it using the cursor, right-click it, and select Copy.

## Step 8

    nano Grub_Pass

## Step 9

* Right-click in the file and paste the password. Save and exit the file.

## Step 10

* Right-click the terminal, and click New Tab to open another terminal tab.

## Step 11

    su -

## Step 12

     nano /etc/grub.d/00_header 

## Step 13

* Scroll to the end of the file and insert the following lines:
* * cat <<EOF
* * set superusers="[user]"
* * password_pbkdf2 [user] [paste the generated code copied above here]
* * EOF
* Set the user as "student" and use the code generated earlier.
* Save and exit the file

## Step 14

    update-grub

## Step 15

* Use the command reboot to reboot the workstation, and enter the Grub console by pressing C when the splash screen appears.

# Task 2 - VM Restoration

## Step 1

* Close your virtual machine.

## Step 2

* Click the menu icon of your Debian VM and select Snapshots.

## Step 3

* Right-click the name of the VM's previous state and click Restore. 

## Step 4

* Deselect Create a snapshot of the current machine state, and click Restore

## Step 5

* Run the machine and note that it returned to its previous state.