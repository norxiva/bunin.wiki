# Useful Tool Tips in Linux

## axel ( a useful download tool)

### install

    sudo apt install axel

### usage (e.g.)

    axel -n <thread number> <url>


## scp (transfer file between machines)

### usage (e.g.)

    scp <localfile> <username>:<remote_ip>:<remote_path>


## ssh-keygen (create ssh key)

### How to ssh remote machine without password

#### 1. create ssh key

    ssh-keygen -t rsa
    # press enter key straightly

#### 2. scp \~/.ssh/id_rsa.pub to remote machine (\~/.ssh)

#### 3. append id_rsa.pub to ~/.ssh/authorized_keys file

    cat <pub file> >> ~/.ssh/authorized_keys

