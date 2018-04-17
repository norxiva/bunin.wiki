## Install java 8 on Debian with apt

    # deprecated command
    sudo add-apt-repository ppa:webupd8team/java
    # use following command
    echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/webupd8team-java.list
    echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | sudo tee -a /etc/apt/sources.list.d/webupd8team-java.list
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886

    sudo apt update
    sudo apt install oracle-java8-installer


## Reference

http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html

http://www.webupd8.org/2015/02/install-oracle-java-9-in-ubuntu-linux.html
