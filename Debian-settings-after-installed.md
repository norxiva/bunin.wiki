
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

### open useful command alias by uncommenting the following line in .bashrc

    # some more ls aliases 
    #alias ll='ls -l'
    #alias la='ls -A'
    #alias l='ls -CF'
