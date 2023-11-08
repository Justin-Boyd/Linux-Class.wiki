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

# initialize variable and path
FILES="/var/www/html/*";
varPath="/var/log/wwwHash";
tmpPath="/tmp/wwwHash";

# If previous file exists, move it to temp
if [[ -f $varPath ]]
        then mv $varPath $tmpPath
fi
# Create new file for varPath
touch $varPath;

# Write the new hashes to the new file
for f in $FILES 
        do if [[ ! -d $f ]];
                then md5sum -t $f >> /var/log/wwwHash;
        fi ;
done

# The following if/then checks if there is a difference between the files
# (diff -c -lt 2) checks if there are more than two characters different than
# the output.
if [[ $(diff "$varPath" "$tmpPath" | wc -c) -lt 2 ]]
	then echo "The files in the WWW/html folder have not changed."
else
        echo "The files in the WWW/html folder have changed."
        echo "The following are the files that have changed:"
        # Output which file has changed
        diff $varPath $tmpPath;
fi
```