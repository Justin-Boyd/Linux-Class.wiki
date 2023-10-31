# Piping

* Piping is the redirection of stdout to stdin
* It is used to pass outputs to another program or utility.
* The output of the first command becomes the input of the second command.

## Output Redirection & Operators

* Redirect passes output to a file or stream.
* ">" outputs and overwrites a file.
* ">>" appends the output to a file.
* The direction cab (<) is also used as an input.

# Advanced grep & awk

## grep

* grep is an application that filters data.
* It can use stdin as an input.
* Advanced grep commands can search for more complex patterns.
* grep can ignore patterns such as space, upper, and lower.

Flag      Meaning
----      -------
 -i       Ignores case sensitivity
 -v       Outputs non-matching lines
 -c       Counts the number of lines found
 -l       Displays the file names of input files
 -n       Shows the line number of the word
 -r       Recursive; processes all files in the directory

## awk

johnd@debian:/var/log/cups# awk '{print $6 $8}' access_log

* The location of the directory is /var/log/cups.
• print means display on screen.
• $6 means print the words in the sixth field of each line.
• $8 means print the words in the eighth field of each line.
• access_log is the name of the file for which the command is executed.

* By default, awk uses white space to separate fields. You can set a custom separator using the -F flag. For example, -F “:” will set the colon character (:) as a separator.

## Additional Commands

* head - outputs the first 10 lines in a file.
* tail - outputs the last 10 lines of a file.
* sort - reorders the output of a file by number, date, text, etc
* cut  - text delimiter that cuts strings with a specified character and prints the delimited text based on selected fields.
* wc   - displays the number of lines, words, bytes, and characters in a file. 
* more - displays the data of a file and the enter key can be used to scroll down
* less - displays the data of a file and the arrow keys can be used to scroll up

# Users

## User Types

* Regular users do not have permission to run system-related actions
* Regular users configured as sudoers can use the sudo command to acquire privileges to run otherwise prohibited commands.
* Root users have the highest permissions and can run any action.

## Creating & Deleting Users

* adduser - Creates a user and sets its password and home folder based on the content of /etc/skel
* useradd - Creates a user without a password, which must be set manually
* deluser - Deletes a user

## /etc/skel

* A template directory for new users
* It contains several files and directories.
* New users inherit them in their home directories.

# Password Management

## login.defs

* login.defs controls user password policy.
* It is activated during the useradd stage.
* Other utilities get default values from the file.
* The file is in the /etc directory.

## Users & Passwords

* /etc/shadow - A file with local user passwords that are encrypted with special Linux encryption or hashed
* /etc/passwd - A file that contains user information without passwords and is displayed in plain text format
* Every user has a user identifier (UID) for resource access.

# Groups

* Users are identified by UIDs.
* Users can be added to groups.
* Groups are identified by GIDs.
* Groups apply permissions to all included objects without exception.

## Creating & Deleting Groups

* Creating groups requires high-level permissions.
* Group names must be unique.
* Groups do not contain users upon creation.
* groupadd <name> - creates a new group.
* groupdel <group_name> - deletes a group.

## usermod

* Use the usermod command to change or add a user group.
* The -a flag means append, while -G means groups.
* The command consists of two parts: The first argument is the group name. The second is the username.

## Sudo Group

* To add a user to a sudo group, edit the /etc/sudoers file.
* sudoers contains a list of users with high-level permissions.
* Another way to grant users sudo permissions is to add them to the sudo group.
* Sudo groups are built-in groups created during the OS installation process.
* By default, sudo group users have the same permissions as root users.

# Permissions

## File Permissions

* Files have three main action permissions: read, write, and execute.
* Permissions can be different for users, file owners, and groups.
* Root typically is the only user that has permission to work with configuration files.
* The first three letters are user permissions.
* The second three letters are group permissions.
* The third three letters are permissions for everyone else.

## chmod

* Setting permissions is done using the chmod command.
* The number in the command represents the permission level.

## UGO vs Numeric

                   UGO                Numeric
     Read, write, and execute (rwx)       7
               Read and write (rw-)       6
             Read and execute (r-x)       5
                    Read only (r--)       4
            Write and execute (-wx)       3
                   Write only (-w-)       2
                 Execute only (--x)       1

## Common File Permissions

               UGO                Numeric
           -rwxrwxrwx               777
           -rw-rw-rw-               666
           -rwx--x--x               711
           -rwxr-xr-x               755
           -rwx------               700
           -rw-r--r--               644
           -rw-------               600

## File & Directory Ownership

* The first column refers to the object’s owner.
* The second column refers to the group to which the object belongs.

## chown

chown john:john file.txt

* Setting permissions is done using the chown command.
* The first name is for the user, while the second name is for the group.

## SUID, SGID & PATH

* SUID (Set User ID) - A flag used to provide permissions to run a file as its owner
* SGID (Set Group ID) - A flag used to provide permissions to run a file using group privileges
* PATH is an environment variable.
* * It instructs the shell to find an executable path.
* * The shell follows the path order from left to right.
* * Paths are separated with colons (:)

# Soft & Hard Links

* A soft link is like a shortcut in Windows.
* The link is written to a different directory than the one in which it is saved.

* Hard links are files that are saved to the hard drive.
* Any change in a hard link will cause a change in the soft link.