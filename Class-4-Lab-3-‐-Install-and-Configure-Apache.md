# Step 1

    Open Terminal
    su -

# Step 2

    service --status-all

# Step 3

    netstat -l

# Step 4

    apt install apache2 -y

# Step 5

    service apache2 start
    service apache2 status

# Step 6

    service --status-all

# Step 7

    netstat -l

# Step 8

    Open Firefox

# Step 9

    Browse to 127.0.0.1

# Step 10

    nano /etc/apache2/ports.conf

# Step 11

    Change the listening number from 80 to 8080.

# Step 12

    service apache2 restart
    service apache2 status

# Step 13

    lsof -i | grep apache2

# Step 14

    In Firefox browse to 127.0.0.1 again

# Step 15

    Browse to 127.0.0.1:8080

# Step 16

    Change the listening port back to 80 and verify it was changed via the browser