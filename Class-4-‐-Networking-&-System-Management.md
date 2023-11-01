# Network Testing

## Ping

* The ping command tests network communication by sending packets to the destination and receiving replies.
* Unlike other OSs, regular use of ping in Linux does not limit the number of packets sent.
* The –c flag can be used to limit the number of packets sent.

## Traceroute

* traceroute counts and displays the hops from source to destination.
* All messages from hops between the source and destination are included in the output.
* This enables the paths of packets sent over the network to be traced.

## ip address

* ip address is used to obtain existing addresses on the network.
* Some distributions do not include this binary.
* The ip route show command displays the main routing table.

## ifconfig

* ifconfig is part of a command package called net-tools.
* It displays the network adapter, IP address, netmask, and more.
* Linux OS supports both IPv4 and IPv6.

# Networking Files & Configuration

## dhclient

* Linux can operate as a Dynamic Host Configuration Protocol (DHCP) server or client.
* The dhclient command will request an IP from a DHCP server.
* Some cases require the -r flag, which releases the client’s current lease from the host.

## Static IP Address

* Configuring a static IP address can be done via a command or a change in the configuration file.
* ifconfig adds IP addresses to an interface with the specified mask.
* In some cases, an interface reset or full reboot is required to obtain an IP address. 
* Another way to configure a static IP address is to edit the interface file (/etc/network/interfaces).
* The file can be edited with root permissions.
* After configuring the file, a reboot may be required.

## route

* Displays the routing table and is also used to define a static path in the table
• The destination is typically the general address of the subnet, which is determined by the gateway.
• Genmask must be applied to the destination.
• There are two flags:
* * U = Route is up.
* * G = The specified gateway is in use.

## Route Configuration

* A route can be configured via the CLI.
* The command syntax is ip route add <IP> via <gateway> dev <interface>
* The configuration is not persistent and must be saved to a configuration file.

# Updating & Upgrading

## Package

* A package is an archive file that contains all the files of an application.
* It also lists the installations for other packages that are dependencies of the application.
* Packages are usually installed via a package manager, such as APT or YUM.

## APT Package Manager

* APT is a Debian package manager.
* It can download, install, and remove packages.
* apt install is used for installation.
* apt remove is used for installation removal.

## System Update and Upgrade

* apt update - Updates package lists for upgrades Installation packages are downloaded to /var/cache/apt/archives
* apt upgrade - Installs all available package updates
* apt update && upgrade -y

## Source Lists

* Located in the /etc/apt directory
* The file name is sources.list or could be a number of files in /etc/apt/sources.list.d/
* It points to the available packages and available package versions.
* It also discloses the distributor.

## Repositories

* A user must have root permissions to change the repositories in the source list.
* Software repositories contain software packages.
* Communication with a repository requires the network to be open to other external networks.

# Apache

## Apache Service

* Open-source project for UNIX-based operating systems
* An HTTP web server that hosts web applications
* By default, it is configured to use port 80.
* Can be configured to use port 443 (HTTPS)
* Apache2 is installed using apt install apache2

## Apache Configuration

* The /var/www/html directory contains the main Apache webpages.
* /etc/apache2/apache2.conf is the configuration file that includes global settings.
* index.html is the main file by default.

## Starting the Service

* Starting Services
* * A service can be started using service <service_name> <action> systemctl <action> <service_name>
* Service Continuity
* * Not all services are started when the OS is booted.
* * Services can be enabled using systemctl.

## Service Debugging

* To check the Apache service status, use service <service_name> status
* journalctl is another way to view the service status.
* journalctl retrieves messages from the kernel, systemd services, and other sources.

## Commands

* ps (without arguments)
* * Displays current running services for the specified shell
* top
* * Displays information about running processes, CPU, and memory in real-time
* htop (not installed by default)
* *  Displays a graphical view of the top command output

# Other Applications

## Logwatch

* Logwatch is a system log analyzer and reporter.
* It generates periodic reports based on criteria specified by the user.
* Some Logwatch versions are not supported by older versions of system logs.
* When invoked, Logwatch collects logs from every relevant system resource.

## dmesg

* The dmesg command displays messages from the kernel ring buffer.
* The messages are generated during the computer boot process.
* dmesg is an important diagnostic tool for cases in which a device failure occurs.

## Nginx

* Nginx is a free HTTP server that can also operate as a mail server.
* It features high-level performance, reliability, and simplicity.
* In some respects, Nginx is a better choice than Apache. For example, it is known for more efficient resource usage.

## Additional Applications

* Squid Cache Proxy
* Cups Print Server
* MongoDB
* Gaming Server
* Plex Media Server