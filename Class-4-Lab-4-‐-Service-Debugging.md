# Step 1

    Open terminal
    su -

# Step 2

    service apache2 start
    service apache2 status

# Step 3

    apt install nginx -y

# Step 4

    service nginx start

# Step 5

    systemctl status nginx.service

# Step 6

     lsof -i :80

# Step 7

    nano /etc/nginx/sites-enabled/default

# Step 8

    Scroll down until you see server {…, and change port 80 to 8080. Save and exit

# Step 9

    service nginx start
    service nginx status

# Step 10

    service apache2 status

# Step 11

     lsof -i :80

# Step 12

     lsof -i :8080