Precondiciones: Ubuntu 16.04. Se recomienta instalar SSH.


```
#!bash

sudo apt-get upgrade
sudo apt-get update
sudo apt-get install apache2
sudo apt-get -y install mysql-server
sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql
sudo apt-get install phpmyadmin php-mbstring php-gettext
sudo phpenmod mcrypt
sudo phpenmod mbstring
sudo systemctl restart apache2
sudo apt-get install openjdk-8-jdk
sudo apt-get install tomcat7
sudo bash -c 'echo WEBAPP_ENV=PROD>>/var/lib/tomcat7/conf/catalina.properties'
sudo service tomcat7 restart
sudo apt install maven


```