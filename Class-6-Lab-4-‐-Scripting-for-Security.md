# Task1: Write a Script that Checks for Listening Ports

## Step 1

* Make sure that you are logged in as the root user with the command su -.
* Then create a file for the script using nano and name it CheckPortListen.sh. 

## Step 2

* Define a new variable logFile for the file path /var/log/openPorts, which will be used later on to save a report about open ports.
* Remember: Capitalization matters in scripting, since it is case-sensitive

## Step 3

* Write an if-then statement that uses netstat and grep to create a new log file in the previously defined /var/log/openPorts path, if one does not exist. It should contain only the tcp and tcp 6 listening ports. 

## Step 4

* Define two new variables that will use md5 to hash the original log file and current netstat log, and use cat, grep and echo to filter and print only the required information and hashes.

## Step 5

* Write an if-then statement that compares the two variables from step 4, and prints whether or not the list of open ports changed. If the list changed, the if-then statement should also print the current list of open ports

## Step 6

* Grant the CheckPortListen.sh script execute permission with the command chmod +x CheckPortListen.sh

## Step 7

* Next, run it for the first time to build the baseline

## Step 8

* Use another terminal tab and create another port listener with the nc tool, using the command nc with the -l flag which opens the port in the workstation.
* For example: nc -lv
* This command uses the netcat tool to open a random port on the local workstation. The -v (verbose) flag is used to view what netcat is doing.
* Note: You will learn later in the program about netcat.

## Step 9

* Rerun the script while the port listener used in step 7 is active, to check if the port listing changed. Use the following command: ./CheckPortListen.sh

## Step 10

* Is there any change in the output?
* The output changed since the port listing changed.

# Task 2 (Extra): Combine Crontab with the Script

## Step 1

* Install the Crontab tool by first using the apt update command. 
* Then run apt install cron

## Step 2

* Use the crontab -e command, and select the nano text editor to create a routine process that will run the CheckPortListen.sh script every five minutes. 

# Final Bash Script

```
#!/bin/bash

# Path to write the logs to
logFile="/var/log/openPorts";

# If the log does not exist in the current path, create a new log
if [[ ! -f $logFile ]];
        then netstat -l | grep LISTEN | grep -v unix > $logFile;
fi

# Read the md5
orgHash=$(md5sum -t $logFile | cut -f 1 -d " ");
echo "[+] The original hash is: $orgHash";

newHash=$(netstat -l | grep LISTEN | grep -v unix | md5sum -t | cut -f 1 -d " ");
echo "[+] The new hash is: $newHash";

# compare between the hashes
if [[ $orgHash != $newHash ]];
then
	echo "[-] There are changes in ports, this is the new port list: "
	echo 
	netstat -l | grep LISTEN | grep -v unix;
else
	echo "[+] The port list hasn't changed";
fi
```