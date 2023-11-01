# CLI & Terminal Emulators

## Command-Line Interface (CLI)

* CLI accepts textual commands.
* Scripts are executed via the terminal.
* Terminal is an application.

## Shell Types

* SH is a command line interpreter.
* Bash is an improved version of SH.
* Zsh has extensions and simplifies SH usage.

# Command Structure

## Commands

* Commands are used to configure the system and represent existing data.
* Commands include letters, numbers, and characters.
* They automate processes in the operating system.

## Command Breakdown

root@debian:/etc# Command [option] [argument]

1. The user name is root.
2. The machine’s name is Debian.
3. ‘/etc’ is the current path
4. ‘#’ stands for root user
5. Command is the execution string.
6. Option represents extensions.
7. Argument is the “what and where” of the command.

* A dollar sign ($) represents a regular user.
* A number sign (#) represents the root

## System Commands

* whoami - Returns the current user name
* pwd - Finds the current system location
* uname - Gets information about the operating system

# File System Structure

## Directories

* /dev
* /etc
* /media
* /usr
* /var

## File System Navigation

* cd means Change Directory.
* It enables you to navigate to a different directory.
* The location upon login is typically the home directory.

## Change Directory (cd)

* Absolute path - “/” indicates the root folder. Navigating to a path from the root is known as using an absolute path.
* Relative path - Navigation to directories without specifying the root and relative to the working directory is known as using a relative path.
* The cd command is used to navigate in the file system.

## Moving Through Directories

* cd ..
* * Return to the parent folder.
* cd ~
* * Go to the user’s home directory.
* cd /
* * Go to the root folder.
* cd -
* * Return to the previous folder

# Listing Files

## ls Command

* The ls command lists items in the directory.
* The command can also show file permissions.

## Hidden Files

john@Debian:/# ls -la

* -a lists all hidden files
* .profile contains definitions for a shell environment
* .bashrc initializes an interactive shell session
* .bash_history stores historical user commands
* A single dot represents the current directory.
* Double dots represent the parent directory.

## Help for Commands

* man - Opens the manual for a specified binary.
* --help - Displays helpful information about binary usage.
* whatis - Displays an informative line from a binary’s manual.
* find - Used to search for files in the file system.
* whereis - Displays the location of a binary, its source, and its manual in the file system.
* which - Displays the location of an executable.

# Working with Files & Folders

## Files

* Ordinary files contain data, text, or program instructions.
* Directories store both special and ordinary files.
* Some special files provide access to hardware.

## Creating Files & Folders

* The touch command is used to create files.
* The mkdir is used to create directories and folders.

## Deleting Files & Folders

* rm <file name>
* rmdir <directory name>
* Files, folders, and directories can be deleted using various commands.
* rm does not remove directories by default, and the –r flag is required.

## Copying Files & Folders

* cp <file name> <destination>
* When copying a file or folder, first the original location is specified, and then the destination. During this operation, the file can also be renamed.

## Moving Files & Folders

* mv <file name> <destination>
* When moving a file or folder, first the original location is specified, and then the destination. During this operation, the file can also be renamed.

## Additional Linux Commands

* cat – Short for “concatenate”. Reads files sequentially and displays their contents within the terminal.
* lsblk – Reads the file system and provides available block information.
* ps – Displays the currently running Source processes.
* Ss – Socket statistics command that can be used in place of netstat
* Tail – Used to display the tail end of a text file or piped data. Great for monitoring logs in real-time
* For more information on these commands and their switches, please refer to their related man or help pages from within a Linux terminal.

# Data Streams

## Standard Streams

* stdin is when the input (command) is sent for execution.
* stdout is the result returned from the command.
* stderr is an error that was sent due to an issue with the execution.

## Writing & Reading Files

* echo - Prints the sent content as an output to the user.
* echo “content” > filename – overwrites the content
* echo “content” >> filename – appends the content

## Vim

* A terminal-based text editor
* Work with Vim can be in Insert mode or Command mode.
* Vim is useful for programming since it features colored lines based on the type of code.

## Nano

* A text editor operated via the terminal
* Performing actions via the terminal requires Ctrl key combinations.
* Nano includes many special options.

## Gedit

* Similar to Notepad in Windows OS
* Can be opened from the CLI or an application center.
* Terminating the Gedit process from CLI will close it without saving data.

# Grep Basics

* Grep is typically used to filter text.
* The output is a displayed word (if it exists in the specified document).
* Grep can filter data in multiple files.

# Find & Locate

* find is the most accurate search command.
* find searches the entire directory structure versus the file system database
* locate is older than find.
* Update the database index using the updatedb command.
* locate finds results faster than find.
* Each command has its advantages and disadvantages. Try them on your own.

# History Command

## History & Bash_history

* History is a command that lists commands that were run.
* Bash_history is a hidden file that stores commands run by users.
* Bash_history saves commands run during each session and runs continuously until the shell is terminated.

## Historical Command Log

* Commands that are run are saved in a log in the OS.
* An exclamation mark (!) can be used to complete commands that were run, instead of showing the exact commands.
* The History command will display the exact commands that were run. 