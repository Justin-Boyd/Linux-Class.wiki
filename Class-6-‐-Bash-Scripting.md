# Bash Scripting Introduction

## Alias

* The shell interpreter checks for an alias when a command is used.
* To set up a persistent alias, edit the ~/.bashrc file.
* The Linux system has a hierarchy of commands:
* * If there is no alias, it will look for a function.
* * If there is no function, it will look for a built-in command.
* * If there is no built-in command, it will search for an executable file in the PATH.

## Bash Scripting

* Anything that can be run as a command can be inserted in a shell script.
* The terminal opens a new session or sources the script into the current session for the script to run.
* Commands are usually written in plain text.

## Hashbang

* Also known as shabang, shebang, pound-bang, or hash-pling
* Announces the interpreter path
* Must be added to the first line of the script
* No spaces are used in shebang.
* Script execution is done with ./<script name>, .<script name>, path/<script name>, or bash <script name>
* A script must have executable permissions to run.
* An interpreter is an application or program that can translate and execute code written in a high-level programming language

## Vareiables

* Variables are created with value assignments (variable=value).
* No spaces are used in the command.
* Variables do not have data types.
* To call a variable in the script, use the prefix $<variable>

# Script Input & Output

## read & echo

* read <variable_name>
* * Gets user input and assigns it to a variable
* echo <text to show on screen>
* * Prints the text after the word echo

## read

* The read command reads a single line from user input.
* It adds a new line character at the end of the line.
* Using the -ep option, read creates a message for the user without requiring the first echo.

## Command Separators

* $(command) saves the variable as the command output.
* Use a backtick (`) when combining commands.
* Commands can be separated using semicolons (;).
* The output of the script will be the current username and a list of all items in the directory.

## logical Operators & pipe

* && will execute the second command if the first succeeds.
* || will execute the second command if the first fails.
* | will send the stdout of the first command to the second command.
* Other command separators can be used as well.

# Conditions

## Condition Operators

* Conditions ask the if question, and the response will be true or false.
* Logical operators can be included in a single line using &&, which represents AND.
* || is used for OR.

## Operators

* =    -  Equals
* !=   -  Does not equal
* -lt  -  Less than (number)
* -gt  -  Greater than (number)
* -eq  -  Equals (number)
* <>   -  Less than and greater than (string)

## if, then, else

* if must have fi at the end of the statement.
* Use a semicolon when if and else are in the same line.
* Use square brackets for mathematical expressions or string comparisons

## elif

* elif is a combination of else and if.
* To use elif, you must check for a condition.
* elif tries to run when if fails.
* If else exists, it will be the last condition checked.

## for Loop

* A loop statement repeats a task.
* The i in the loop command is a variable that represents values in a range, like {1..255}
* After the for parameter in a loop is defined, the action is specified.
* A loop can be created either with for or while.

## do Parameter

* The do parameter defines the action to perform if the condition is true.
* The do action follows the for parameter.
* done closes the action’s specification.

## while Loop

* A loop statement repeats a task.
* In the example on the right, each iteration will print the value of x and then add 1 to the value.
* Each time an iteration begins, the condition will be checked to see if it is true.
* A loop can be created either with for or while.

## Exit Status

* Every command has an exit status code.
* The exit status syntax is echo $? and is run from the terminal window.
* A successful command output would be 0.

## Testing the Exit Code

* The exit code can be tested by adding it as a line in the script or as a CLI command.
* In the example in red, the $? represents the exit code.
* 0 is the response code for a successful statement.
* If a statement fails, the status code will vary in accordance with the error code.

## diff

* diff stands for difference.
* The function compares two files and outputs the differences.
* If the files are identical, diff does not produce an output.

# Arithmetic Operators

## let Command

* let is a built-in command used to evaluate arithmetic expressions.
* It converts a variable to an arithmetic expression.
* The let command does not require spaces.
* If a space is needed in the expression, it should be placed within quotation marks.

## Mathematical Equations

* Arithmetic can be used to express calculations:
* * + : addition
* * - : subtraction
* * * : multiplication
* * / : division
* Using a double plus sign before or after the variable increments the value by 1.
* Variables are remembered by their place in the flow.
* The last variable that is calculated will be the final value.

## Arithmetic Operator Types

    #!/bin/bash
    NUM=7
    let NUM-=3
    let NUM+=2
    let NUM*=2
    let NUM/=3

    echo $NUM



* In the example above, the output will be 4 because it solves the NUM variable in each of the equations.

## expr

    #!/bin/bash
    expr 7 + 7
    sum=$(expr 2 \* 3)
    echo $sum



* A simple expression will calculate the sum and print the stdout
* $sum is saved as a variable and can be reused in the script.

## Double Parentheses

    #!/bin/bash
    a=2
    b=3
    sum=$((a + b))
    echo $sum



* In the example above, the output ($sum) will be 5.
* Note that double parentheses can be used for variables that include two expressions.

# Archives

## zip & unzip

* After installation, the zip binary is in the Debian /bin directory and can be called using the zip command.
* Options can be added to the command.
* The -d flag exports the content during the unzip process.
* The -u flag updates the archive.

## Zipping Files

* Zip is not installed by default in the Debian distribution.
* The zip command will compress the specified files.
* A list of files that were added will be displayed at the end of the command.

## Unzipping Files

* Unzipping compressed archives is done the same way as zipping them.
* The zipped folder must be specified.
* To export the zipped content to a different folder, use the -d flag.
* By default, files will be decompressed to the same directory unless otherwise specified using the -d flag.

## Compression Tools

* gzip
* bzip2
* xz
* tar

## Tar Archive

* Tar is typically used by Linux system administrators to back up data.
* It creates archive files that can be moved easily from one disk to another.
* Adding a z will create a Gzip compressed tar archive.
* -czPvf means the following:
* * c: Create a new archive.
* * z: Compress using Gzip.
* * P: Preserve path names.
* * v: Show a list of processed files.
* * f: Specify the archive name.

# File Integrity

## Hashing

* Hashing is the process of generating a value from a string or text using a mathematical algorithm.
* Hashes are used for almost any type of digital content, including text, documents, images, and more.
* Linux has a built-in command for checksum generation.
* Hashes are a cryptographically secure one-way algorithm.
* The most popular hashing utility in Linux is md5sum.
* Note: MD5 is no longer a secure hashing algorithm.

## Hashing Tools

* b2sum
* cksum
* md5sum
* sha1sum
* sum

# Crontab

## Cron & Cron Table

* Crontab is a tool that stores scheduled tasks for cron’s execution.
* Cron tasks can only be run for users who created them, with the exception of a root user.
* Task settings are configured using commands.
* Cron can be edited (as a file) using any text editor
* Important cron flags include the following:
* * e: Edits the file
* * l: Lists tasks
* * r: Removes tasks

## Crontab Text Editor

    crontab -e




* When cron is started for the first time, you need to specify the text editor.

## Crontab Structure

00 18 * * 2 /root/scripts/script.sh

* Command breakdown:
* * The minutes equal zero.
* * The hour specified is 6 p.m.
* * All days in the month are specified.
* * All months are specified.
* * The day specified is Tuesday since it is the third day of the week (the count starts at 0).
* * The system will navigate to the path of the script and execute it.
* The example above sets a task to run a script every Tuesday at 6 p.m.

## Task Scheduling

* minutes   -  0-59
* hours  -  0-23
* day of month  -  1-31
* month  -  1-12 or name of the month
* day of week  -  0–6 (0 = Sunday) or name of the day

## Crontab Configuration

1. Use external scripts from trusted sources.
2. Use the proper permissions in the script that cron runs.
3. Use allow-list users.
4. Disable root entry.
5. Avoid using tasks that require passwords.
6. Run the task as a user utilizing only the required privileges.
7. Chain commands for fewer processes and less exposure.
8. Do not allow unusual tasks.