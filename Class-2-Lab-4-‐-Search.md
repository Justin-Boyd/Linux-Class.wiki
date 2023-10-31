# Task 1: Searching Content

## Step 1

* Open the terminal

## Step 2

    find /var/ -name dpkg.log

## Step 3

    find /var/ -name dpkg.log 2>/dev/null

## Step 3

    grep firefox /var/log/dpkg.log

## Step 4

    find /bin/ -name *.sh 2>/dev/null

## Step 5

    grep -rw password . --color

# Task 2: View Command History

## Step 1

    cat .bash_history

## Step 2

    echo > .bash_history
    history -c

## Step 3

    cat .bash_history