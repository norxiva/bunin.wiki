## Debian information

version: 8.7.1

### open useful command alias by uncommenting the following line in .bashrc

    # some more ls aliases 
    #alias ll='ls -l'
    #alias la='ls -A'
    #alias l='ls -CF'

### sudo install by root

#### 1. install sudo
    apt update
    apt install sudo

#### 2. add write authority of sudoers file

    chmod +w /etc/sudoers

#### 3. open sudoers file

    # User privilege specification
    root    ALL=(ALL:ALL) ALL

#### 4. add one line below the line of root user privilege

    norxiva ALL=(ALL:ALL) NOPASSWD:ALL

### modify ip and hostnamme after clone virtual machine

* modify ip in /etc/network/interfaces 
* modify hostname in /etc/hosts and /etc/hostname
* at last reboot it

### install axel ( a useful download tool)

    sudo apt install axel

#### usage

    axel -n <thread number> <url>

### scp usage

e.g.

    scp <localfile> <username>:<remote_ip>:<remote_path>

