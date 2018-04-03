# Spark Quick Start

## download spark package

    axel -n 10 http://mirror.bit.edu.cn/apache/spark/spark-2.2.1/spark-2.2.1-bin-hadoop2.7.tgz

## decompress and mkdir spark home directory

    sudo mkdir /usr/local/spark
    tar xvf spark-2.2.1-bin-hadoop2.7.tgz
    sudo mv spark-2.2.1-bin-hadoop2.7 /usr/local/spark

## config environment (~/.bashrc)

    export SPARK_HOME=/usr/local/spark/spark-2.2.1-bin-hadoop2.7/
    export PATH=$PATH:$SPARK_HOME/bin
    
## spark-shell


