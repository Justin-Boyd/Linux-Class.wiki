# Linux External Mounting

* Have you ever thought about what would happen if you loaded a live OS on your computer when an OS is already installed?
* What happens to the folders of the original OS?
* What happens to the resources (RAM and HDD)?

## Live OS

* Kali Live mode does not install instances but instead uses guest resources.

## Resources

* Folders of the original operating system are visible in the file system of the live OS after mounting.
* When the live OS is running, it can use the HDD for storage if configured to do so.
* Live OS does not need to be installed; it can run from memory without an HDD or SSD in the computer.

## Partitions

* /boot
* /dev
* /sys
* /proc

# Boot Protection

## What is Grub?

* A bootloader available from the GNU project
* Allows OS boot selection and resource linking and loading
* Contains names of drivers and disk and partition locations

## Grub Encryption

* Grub configuration is based on a configuration file located in /etc/grub.d called grub.cfg.
* Grub configuration is accessed by pressing the e key during the boot process.
* It is recommended to back up the password hash and configuration file for recovery purposes.

## Disk Encryption

* To encrypt an entire disk, it is essential to enable LVM during the Debian installation.
* Files will be available in readable form after the system is unlocked by a trusted user.
* Some organizations may decide to use file level encryption instead of disk encryption.
* Encrypting disks has advantages and disadvantages.

## LUKS

* Linux Unified Key Setup uses the dm -crypt module as a kernel mapper.
* Provides a strong passphrase based on the AES cipher method
* A good solution for protection of removable storage media and disk drives

# PAM

## What is PAM?

* Pluggable authentication module
* Performs authentication, authorization, and modification
* Can control who can run su (switch user command)
* Password policies can be configured using PAM.

## PAM Responsibilities

* Checks user accounts based on conditions, such as user expiration date
* Authenticates users to third-party password systems
* Enforces password policies
* User sessions are created after users successfully authenticate.
* OpenPAM is an alternative Linux-based PAM.

## Password Policies

* PAM can prevent the reuse of old passwords
* Enforcing PAM ensures uniform operation among users.
* PAM is divided into modules that can interface with services like SSH.

## PAM Packages

* Cracklib-runtime is a library that prevents users from choosing passwords that can easily be cracked.
* Libpam-pwquality provides common functions for password quality checks and rates passwords based on their randomness.

## Tokens

* auth             -  Checks if users are who they claim to be required Control flag for module usage
* pam_listfile.so  -  A module used to deny or allow services based on arbitrary files
* onerr            -  Should be set to fail (module argument for various system operations)
* item             -  User (specifies what is listed)
* sense            -  Allow (specifies which action to take)
* file             -  /etc/ssh/sshd.allow (argument; specifies a file containing one item per line, such as a username)

# SELinux & AppArmor

## What is SELinux?

* A security feature that allows more enhanced user control
* Grants control over who can edit, upload, and move files in the system
* SELinux has several installation packages, each containing its own control management.

## SELinux Policies

* A policy is a set of rules that power the SELinux security engine.
* Policies grant access to files, devices, users, applications, and processes.
* Processes run in domains and denied process access requests are logged.

* Multi-Layer Security (MLS):
* The security level is based on sensitivity and category.
* Users and processes are called subjects, and files and devices are called objects.

## What is AppArmor?

* Loads modules as profiles and analyzes them
* Can enforce profile rules and alert when rules are violated
* Includes a learning mode that can block profiles based on unusual behavior

## SELinux vs AppArmor

* SELinux
* * Manually configured
* * Complex configuration
* * Recommended for advanced users
* * Includes documentation
* * Supports auditing and logging

* AppArmor
* * Has self-learning features
* * Easier configuration
* * Can be used by beginners
* * Most documentation files are in the OpenSUSE operating system
* * Includes reports and allows alerting

# Privilege Escalation

## Sensitive Data

* After a successful attack, an attacker will search for sensitive information on a workstation.
* Do not store sensitive information on a workstation.
* Sensitive information must be strongly protected using permissions or encrypted storage.

## Local Attack

* Suppose a web server hosts at least three websites.
* An attacker’s purpose will be to look for a vulnerability in the sites and log in as root.
* In this case, the attacker will have a broader scope of attack possibilities due to the numerous hosted web resources.
* An attacker can upload a PHP file from one of the websites using the name of a common host server.

## Privilege Escalation

* PE = privilege escalation
* Attackers typically try to get root passwords through PE.
* They often use tools customized for this purpose.
* CVEs for specific versions and systems should be studied.

## Root Passwords

* Must be complex and should not appear in dictionaries
* Upon a successful PE, an attacker may get access to a root password and change it.
* Do not use root credentials in services and crontab.
* Root passwords must be different in each machine.
* Passwords generally are not easy to crack, but of all the password types, local passwords are the easiest to crack.

## Wildcard Injection

* Wildcards are symbols that represent one or more characters.
* Wildcards are used because characters they represent may be reserved for special system operations.
* Wildcards are interpreted by the shell before they are executed.
* Inserting commands as data in files can lead to PE without having to use tools.

## Misconfiguration

* Configuration mistakes are made by system administrators.
* File misconfiguration can lead to backdoors and weak spots.
* Keeping the default configuration for services invites attackers to execute simple attacks.
* Some Linux interfaces require a high level of knowledge, which means hackers with such knowledge often have an advantage.

## LinEnum

* Gathers information for PE
* Checks for application misconfigurations

## pspy

pspy displays commands executed from the host.

# Crontab Security

## Script Tasks

* Use scripts to maintain the domain or network.
* Scripts are taken from external resources or internal directories.
* Using Bash scripts as automated tasks makes a system administrator’s work easier.
* Attackers can use scripts for malicious purposes.
* Scripts can be edited, and lines can be injected in scripts for maintenance purposes or as part of an attack.

## Task Permissions

* PE can be achieved via crontab with scripts that have Everyone permissions.
* Attackers can modify scripts run by crontab.
* Attackers can replace script files with malicious files