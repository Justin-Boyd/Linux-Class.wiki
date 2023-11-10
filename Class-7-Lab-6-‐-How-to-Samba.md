# Step 1

```
smbclient -L smb-srv -U smbuser
```

# Step 2

```
whoami
```

# Step 3

```
service --status-all
```

# Step 4

```
sudo service smbd start
```

# Step 5

```
nano /etc/samba/smb.conf
```

# Step 6

```
# directory domain controller".
server min protocol = lanman1
```

# Step 7

```
change security = share to
# security = share
```

# Step 8

```
find [lessons]
change path = /smbuser/share/ to
path = /home/smbuser/share/
change read only = yes to
read only = no
```

# Step 9

```
sudo service smbd start
```

# Step 10

```
smbclient //smb-srv/lessons -U smbuser
Password = 0xfr3dy
```

# Step 11

```
nano /etc/samba/smb.conf
append to the end of [lessons] valid users = smbuser
```

# Step 12

```
sudo service smbd restart
```

# Step 13

```
get lesson-11.txt
exit
cat lesson-11.txt
```