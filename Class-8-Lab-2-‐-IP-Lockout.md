# Task 1: Prepare the Lab

## Step 1

* Log in to the Debian VM and change to the root user with the following command: su -
* Then download or transfer the provided log file named ApzEEpi6 to the Debian VM.

## Step 2

* Move the downloaded file to /var/log/apache2/access.log and rename it.
* To move and rename the file, use a single mv command as follows:
```
mv ApzEEpi6 var/log/apache2/access.log
```

## Step 3

* Open /var/log/apache2/access.log with a text editor and find the IP and status code columns. 
* The IP address will be in the first column, and the status code will be in the ninth column
```
nano /var/log/apache2/access.log
```

# Task 2: Create the Script

## Step 1

* Create a file named IPCheck.sh and open it with a text editor
```
touch IPCheck.sh
nano IPCheck.sh
```

## Step 2

* Start the script with the shebang line, then define a variable to a new log file, badIP, in the directory /var/log/

## Step 3

* Use the previously defined variable to write an if-then statement that will create the log (if it does not already exist) in the /var/log/ directory

## Step 4

* Filter the IP addresses (using piping) for the number of 404 errors as follows:
* * Use the awk command to extract only the status code and IP of each line.
* * Use the grep command to filter only lines with 404 status codes.
* * Use the cut command to extract only the IP address.
* * Use the uniq -c command to count the IP address.
* * Use output redirection (>) to save the results in the file in /tmp/hosts
* Notes:
* The awk command refers to the input from the cat command as a table.
* Therefore, the first and ninth columns refer to IP addresses and status codes.
* Using the –f flag in the cut command will parse the IP address and remove the status code from the output of the awk command.
* The uniq -c command will count the number of times each IP appears from the results filtered by the previous commands and output as a table with two columns (count and IP address).

## Step 5

* Add a while loop that reads each line from the /tmp/hosts file used in the previous step. (Do not close the loop; it will continue to run in the next step.)

## Step 6

* Create a variable in the loop that will use the piping and cut commands to count and include only the number of attempts made by each IP address in the /tmp/hosts file.
* The variable will take a line from the appended file (/tmp/hosts) defined as line and cut out the first column of text (the number of times an IP was rejected).

## Step 7

* Create another variable in the loop that uses the piping and cut commands to include all IPs in the /tmp/host file.
* The variable will cut out the second column of text (the list of rejected IPs)

## Step 8

* In the previous loop, write an if-then statement to check if the number of attempts is greater than or equal to three. Leave the if statement open for now.

## Step 9

* Insert the date of the blocked IP and the IP in the file /var/log/badIP

## Step 10

* Print information about the blocked IP address.

## Step 11

* Insert the IP addresses with a /32 CIDR in the Iptables list to drop the connection. Then, end with fi and close the loop.
* The iptables command is the IPv4 netfilter firewall included in the Linux kernel. This command is used to make a rule dropping packets coming from a defined IP/CIDR.
* * -A is used to append a rule.
* * -s refers to the source address.
* * -d refers to the destination address.
* * -j specifies what to do with the packets.
* When combined, this iptables command determines that future packets from the specified IP will be dropped.

## Step 12

* Make the script executable using the chmod command.
```
chmod a+x IPCheck.sh
```

# Task 3: Run the Script & Check the Results

## Step 1

* Run the IPCheck.sh script from the terminal and check /var/log/badIP for the results.

## Step 2

* Use iptables -L to check if the IPs were blocked.

# Final Bash Script

```
#!/bin/bash

# Create log file
logFile=/var/log/badIP

if [ ! -f $logFile ];
	then touch $logFile
fi

# Filter for the number of times IP has received a 404 webpage and write the result into a file.
cat /var/log/apache2/access.log | awk '{print $1" "$9}' | grep 404 | cut -d " " -f 1 | uniq -c > /tmp/hosts
 
# Use while loop to read each line of the file
while read line; 
do 
	# Insert the number of attempts in a variable
 	count=$(echo $line | cut -d " " -f 1);  
 	
	# Insert the IP in a variable
 	ip=$(echo $line | cut -d " " -f 2);

 	# Check if the number of attempts is greater or equal to three
 	if [ $count -ge 3 ];
 	then 
 		echo $(date) $ip  >> $logFile
 		echo "The IP was successfully added to $logFile"
 		echo "The following IP has been blocked $count times by the webserver: $ip" ;

 		# Insert the IP to drop list in iptables
 		iptables -A INPUT -s $ip/32 -d 0/0 -j DROP
 	fi
done < /tmp/hosts 
```