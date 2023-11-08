# Task: Write a Script to Check File Integrity

## Step 1

* In Debian, switch to the root user with the command su – and make sure the /var/www/html directory has files in it (if not, create some with the touch command for the purpose of this lab). 



    cd /var/www/html

    touch file1.html file2.html file3.html

## Step 2

* Change the working directory to the /root directory. Create a text file named WebsiteIntegrity.sh using the nano command that will check whether the files in the /var/www/html have changed.
* Important: The first time that you will run the script it will show that there is a change, since it does not have anything to compare with.



    cd ~

    nano websiteIntegrity.sh

## Step 3

* Start the script with the shebang interpreter and create a variable that points to all files in /var/www/html.
* The “*” at the end is a wildcard that points to all files in the html directory.

## Step 4

* Create a variable that points to /var/log/wwwHash that will contain new hashes.

## Step 5

* Create a variable that points to /tmp/wwwHash that will contain the older hashes

## Step 6

* Write an if-then statement that uses the previously-created variables to copy previously-checked hashes from /var/log/wwwHash to /tmp/wwwHash and store them for later comparison.
* Note: -f in the condition will check if there is a file in the path that is tored in the $varPath variable

## Step 7

* Write a line that will create the file /var/log/wwwHash the first time the script is run.

## Step 8

* Write an if-then statement in a for loop that will make new hashes for files in the /var/www/HTML/* directory, and append them to /var/log/wwwHash
* Note: The for loop will iterate through the items in the path stored in the $files variable. For each item, it will check if it’s not a directory, and if it is not, it will create an md5 hash for that file and save the hash in the file /var/log/wwwHash.

## Step 9

* Write an if-then statement that compares the hashes located in the /var/log/wwwHash and /tmp/wwwHash files. If a change was made, the if-then will report whether or not the file changed, and which files were changed.

## Step 10

* Save the changes and exit the script file by pressing Ctrl + x. 
* Type Y and press Enter to save the script.

## Step 11

* Grant the script file execution permissions with the command chmod +x WebsiteIntegrity.sh, and run the file for the first time with the command ./WebsiteIntegrity.sh.
* It should generate a baseline for further checking



    chmod +x WebsiteIntegrity.sh

    ./WebsiteIntegrity.sh

## Step 12

* Modify any file at /var/www/html/ and run the script again

## Step 13

* Does the script recognize which file changed?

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
then 
        echo "The files in the WWW/html folder have not changed."
else
        echo "The files in the WWW/html folder have changed."
        echo "The following are the files that have changed:"
        # Output which file has changed
        diff $varPath $tmpPath;
fi
```
