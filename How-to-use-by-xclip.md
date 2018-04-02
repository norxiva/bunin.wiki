
# Install xclip

    sudo apt install xclip

# copy to clipboard

    ls -al | xclip
    pwd | xclip

# copy file content to clipboard

    xclip /etc/apt/source.list

# output to standard output

    xclip -o
    xclip -o > ~/output.txt