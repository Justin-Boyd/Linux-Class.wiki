# Task 1: Generate an SSL Key and Configure Apache to Use HTTPS Communication

## Step 1

* Log in to the Debian VM and switch to the root user by running su -.
* Use the following openssl command to generate a self-signed key:
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache_selfsigned.crt
```
* Make sure to fill in the prompts correctly. The most important line requests the Common Name (server FQDN or YOUR name). You need to enter Debian as the domain.
* Note: You should fill in the details that suit you, and the common name should be localhost.

## Step 2

* To cause Apache to use SSL, use Nano to create a new file under /etc/apache2/conf-available/ named ssl.conf.
* Use the following command:
```
nano /etc/apache2/conf-available/ssl.conf
```

## Step 3

* Paste the following SSL configuration in the file:
```
SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLHonorCipherOrder On
#Disable preloading HSTS for now. You can use the commented out
#header line that includes the "preload" directive if you understand
#the implications
#Header always set Strict-Transport-Security
"maxage=63072000;includeSubDomains; #preload"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
#Requires Apache >= 2.4
SSLCompression off
SSLUseStapling on
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
#Requires Apache >= 2.4.11
SSLSessionTickets Off
```

## Step 4

* Using Nano, open the file /etc/apache2/sites-available/default-ssl.conf and run
the following:
```
nano /etc/apache2/sites-available/default-ssl.conf
```

## Step 5

Add the following line below webmaster@localhost: 
```
ServerName Debian
```

## Step 6

* Change the path of the line SSLCertificateKeyFile to
```
/etc/ssl/private/apache-selfsigned.key
```
* Cchange the path of the line SSLCertificateFile to 
```
/etc/ssl/certs/apache_selfsigned.crt
```
* These lines redirect the certificate and the key so that Apache knows where they
are.

## Step 7

*  Tell the server to redirect HTTP to the server to use HTTPS instead by editing the following file with Nano:
```
nano /etc/apache2/sites-available/000-default.conf
```
* In the file, in VirtualHost configuration blocks, add a redirect instruction that sends all traffic to the SSL version of the site by adding the following line:
```
Redirect “/” “https://Debian/”
```
* Note: We can use https://Debian because we are the only users who access that website and its localhost. We would work with FQDN or the external domain name for other users.

## Step 8

* Use the following command to activate SSL and the headers:
```
a2enmod ssl && a2enmod headers
```

## Step 9

* Use the following command to enable default-ssl:
```
a2ensite default-ssl
```

## Step 10

Use the following command to execute the configuration file:
```
a2enconf ssl
```

## Step 11

* Check your configuration with the command 
```
apache2ctl configtest
```
* Restart the Apache service with 
```
systemctl restart apache2
```

## Step 12

* Test the encryption. From your Debian machine, open the browser and enter https://Debian.
* Note: Because we created a certificate that was not signed by one of the browser’s trusted certificate authorities (CA), you will see a warning
* Click Advanced and then click Accept the Risk and Continue.
* You should see a lock icon in the URL.