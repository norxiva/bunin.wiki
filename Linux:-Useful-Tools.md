## axel ( a useful download tool)

### installation

    sudo apt install axel

### usage
    axel -n <thread number> <url>

## scp (transfer file between machines)

### usage

    scp <localfile> <username>:<remote_ip>:<remote_path>

## ssh-keygen (create ssh key)

### How to ssh remote machine without password

#### 1. create ssh key

    ssh-keygen -t rsa
    # press enter key straightly

#### 2. scp \~/.ssh/id_rsa.pub to remote machine (\~/.ssh)

#### 3. append id_rsa.pub to ~/.ssh/authorized_keys file

    cat <pub file> >> ~/.ssh/authorized_keys

## xclip (clip in command line)

### installation

    sudo apt install xclip

### copy to clipboard

    ls -al | xclip
    pwd | xclip

### copy file content to clipboard

    xclip /etc/apt/source.list

### output to standard output

    xclip -o
    xclip -o > ~/output.txt
