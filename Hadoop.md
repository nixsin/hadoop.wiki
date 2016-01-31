# Setting up Hadoop on Debian

## My debian version
`cat /etc/*-release`  

RETTY_NAME="Debian GNU/Linux 7 (wheezy)"  
NAME="Debian GNU/Linux"  
VERSION_ID="7"  
VERSION="7 (wheezy)"  
ID=debian  
ANSI_COLOR="1;31"  
HOME_URL="http://www.debian.org/"  
SUPPORT_URL="http://www.debian.org/support/"  
BUG_REPORT_URL="http://bugs.debian.org/"  

## Install JDK
`sudo apt-get install oracle-java8-set-default`

## Add Hadoop Group and User:
`sudo addgroup hadoop`  
`sudo adduser --ingroup hadoop hadoopuser`  
`sudo adduser hadoopuser sudo`  

## Setup SSH Certificate for password-less login
`ssh-keygen -t rsa -P ''`  
`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`  
`ssh localhost`  

## Download Hadoop 2.7.2
`cd ~  
`wget http://www.trieuvan.com/apache/hadoop/common/hadoop-2.7.2/hadoop-2.7.2.tar.gz`  
`sudo tar vxzf hadoop-2.7.0.tar.gz -C /usr/local`  
`cd /usr/local`  
`sudo mv hadoop-2.7.0 hadoop`  
`sudo chown -R hadoopuser:hadoop hadoop`  

## Setup Hadoop environment variables
`cd ~`  
`nano .bashrc`
### Append following variables
`export JAVA_HOME=/usr/lib/jvm/java-8-oracle/`  
`export HADOOP_INSTALL=/usr/local/hadoop`  
`export PATH=$PATH:$HADOOP_INSTALL/bin`  
`export PATH=$PATH:$HADOOP_INSTALL/sbin`  
`export HADOOP_HOME=$HADOOP_INSTALL`  
`export HADOOP_MAPRED_HOME=$HADOOP_INSTALL`  
`export HADOOP_COMMON_HOME=$HADOOP_INSTALL`  
`export HADOOP_HDFS_HOME=$HADOOP_INSTALL`  
`export HADOOP_YARN_HOME=$HADOOP_INSTALL`  
`export HADOOP_CONF_DIR=$HADOOP_INSTALL/etc/hadoop`  

### modify the $JAVA_HOME value in the hadoop-env.sh 
`cd /usr/local/hadoop/etc/hadoop`  
`nano hadoop-env.sh`  
Modify export java to `export JAVA_HOME=/usr/lib/jvm/java-8-oracle/`  

## Verify Hadoop installation
`hadoop version`

https://www.drweiwang.com/install-hadoop-2-2-0-debian/