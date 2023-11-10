# Step 1

```
nmap -sV web-server
```

# Step 2

```
nmap --script=http-enum web-server
```

# Step 3

```
sudo apt install libapache2-mod-security2
```

# Step 4

```
sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
```

# Step 5

```
sudo nano /etc/modsecurity/modsecurity.conf
F6
SecRuleEngine
Change it from DetectionOnly to On
Save the file and exit
```

# Step 6

```
git clone https://github.com/SpiderLabs/owasp-modsecurity-crs.git /home/sysadmin/owasp-modsecurity-crs
```

# Step 7

```
cd /home/sysadmin
sudo mv owasp-modsecurity-crs/crs-setup.conf.example /etc/modsecurity/crs-setup.conf
```

# Step 8

```
sudo mv owasp-modsecurity-crs/rules/ /etc/modsecurity
```

# Step 9

```
sudo nano /usr/share/modsecurity-crs/owasp-crs.load
F6
search for Include /etc/modsecurity/crs/crs-setup.conf
change to # Include /etc/modsecurity/crs/crs-setup.conf
save and exit
```

# Step 10

```
sudo nano /etc/apache2/conf-available/security.conf
F6
Search for ServerTokens
Change OS to Prod
F6
Search for ServerSignature
Change On to Off
Save and exit
sudo service apache2 restart
```

# Step 11

```
nmap -sV web-server
```

# Step 12

```
nmap --script=http-enum web-server
```