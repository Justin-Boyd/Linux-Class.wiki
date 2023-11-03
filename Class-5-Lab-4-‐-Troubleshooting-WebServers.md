# Task 1

    sudo service apache2 status
    cat /etc/apache2/ports.conf

# Task 2

    sudo apt install -y nginx

# Task 3

    sudo service nginx start

# Task 4

    sudo cat /var/log/nginx/error.log

# Task 5

    sudo lsof -i :80

# Task 6

    sudo nano /etc/nginx/sites-enabled/default
    Search for server
    change port 80 to 8080

# Task 7

    sudo service nginx restart
    sudo service nginx status 
    sudo service apache2 status 

# Task 8

    sudo lsof -i :80
    sudo lsof -i :8080