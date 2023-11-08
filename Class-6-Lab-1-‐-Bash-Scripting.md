# Task: Design a Penetration Testing Script

## Step 1

* Log into Debian and switch users to root using the su - root command.
* Use Linux commands to write a script that will check for live hosts.
* First, determine the current subnet of your workstation using the ip a command.

## Step 2

* Create and access a Bash script file using nano to create the file pingsweep.sh

## Step 3

* Write a for loop in the Bash script that uses ping to find live hosts on the subnet.
* The script may need to be altered based on the environment.

## Step 4

* Using echo, cat, and grep, overwrite the liveHosts file so it does not contain any data. 
* Note: The file liveHosts will be created by the echo command if one does not exist.

## Step 5

* Create a for loop that will ping all hosts on the network (1..255) and print the results to the terminal. Make the loop append the results to the liveHosts file so only the relevant information is appended. To do so, search the results of the loop for bytes from and append it to the latest version of the liveHosts file

## Step 6

* Save the script, make the script file executable, and run it. To do so in Nano, use Ctrl + O to save, and exit the file using Ctrl + X.
* After you exit Nano, use the chmod +x <file name> command to make the script executable, and use ./ to run the file.
* Note: To stop the script, press Ctrl + Z

# Final Bash Script

```
#!/bin/bash
# Clear file at the beginning of process
echo "" > liveHosts;
# Loop in the range 1 to 255
for i in {1..255};
        do
                echo "[+] pinging 10.0.2.$i";
                ping -c 5 10.0.2.$i | grep "bytes from" >> liveHosts;
done
echo "Done!"
cat liveHosts;
```