# Task 1

    cat /var/log/dpkg.log | grep gnome

# Task 2

    ls /usr/share/help | wc -l

# Task 3

    find /usr/share/help/ -name *.page

# Task 4

    cat /usr/share/help/english/assist.page | wc -l

# Task 5

    cat /usr/share/help/english/assist.page | head -7 | tail -4

# Task 6

    cat /var/log/dpkg.log | grep "status installed"

# Task 7

    cat /var/log/dpkg.log | grep "status installed" | awk '{print $5}'

# Task 8

    ls -laR /usr/share/help

# Task 9

    ls -laR /usr/share/help | awk '{print $5}' | sort -n | tail -1

# Task 10

    awk 'length($0) > 80' /usr/share/help/english/assist.page