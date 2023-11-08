# Task: Write a Bash Script that Backs up Data

## Step 1

* Log in to the root user with the su – command and use the nano command to create a file named backupScript.sh.

## Step 2

* Begin the script by calling the shebang interpreter and defining the /home/ directory as a variable called backup_files, which is the directory that will be backed up. #!/bin/bash must remain at the top of the script so that the interpreter knows to run the script in Bash



    backup_file="/home/"

## Step 3

* Create a variable named dest pointing to the /tmp directory as the backup file destination path.



    dest="/tmp"

## Step 4

* Define a variable named now that will contain the start and end times of the script when it is run as an executable
* Note:
* * The date command will take the current time when the now variable is called.
* * %H will format the output to show the hour when the variable is called.
* * %M will format the output to show the minutes when the variable is called.
* * %S will format the output to show the seconds when the variable is called.



    

    now=$(date +"%H:%M:%S"

## Step 5

* Create two variables and assign the current date and the hostname to them.
* Combine the two variables to a single unique file name and save it to a third variable in combined form.
* Note: Combine the hostname and currentDate variables to an archive_file variable



    CurrentDate=$(date +"%y-%m-%d")
    hostname=$(hostname -s)
    archive_file="$hostname-$CurrentDate.tgz"

## Step 6

*  Use echo commands and the previously defined variables to show which directory is being backed up and where the archive will be saved. Write a separate echo command to show that the backup process began.
* Note: Because the script is still being written, it is important to check that the script is running properly. To do so, save the script, use chmod +x backupScript.sh, and run it with ./backupScript.sh.



    echo "Backing up $backup_files to $dest/$archive_file"
    echo "Process is starting."

## Step 7

* Add another echo command that will print the start time



    echo Script start time: "$now"

## Step 8

* Use the tar command and previously defined variables to write a script that will compress and back up the /home/ directory to the /tmp directory. Use the archive file name
* Note: For more information on all the switches available to the tar command, please visit this link: [https://www.computerhope.com/unix/utar.htm](https://www.computerhope.com/unix/utar.htm)



    tar -czPvf $dest/$archive_file $backup_file

## Step 9

* Print a message saying the script is done and its end time



    echo "backup finished"
    now=$(date +"%H:%M:%S")
    echo Script end time: "$now"

## Step 10

* Save the script file and make it executeable. To do so, use the chmod +x command.

## Step 11

* Run the script using ./backupScript.sh.
* Check the /tmp directory for a .tgz file.
* Extra: To decompress the archive, you can use tar -zxvf filename.tgz.

# Final Bash Script

```
#!/bin/bash
# The path of the folder to back up
backup_files="/home/"

# Backup destination path
dest="/tmp"

# Create variable for the start time
now=$(date +"%H:%M:%S")

# Create archive filename
currentDate=$(date +%Y-%m-%d)
hostname=$(hostname -s)
archive_file="$hostname-$currentDate.tgz"

# Let the user know that the process is starting
echo "Backing up $backup_files to $dest/$archive_file"
echo "process is starting."

# print the start date
echo Script start time:  "$now"  	

# Back up the files using the tar command
tar -czPvf $dest/$archive_file $backup_files

# Print the end status message
echo "Backup finished"

# Create variable for the start/end time
now=$(date +"%H:%M:%S")

echo Script end time:  "$now"
```