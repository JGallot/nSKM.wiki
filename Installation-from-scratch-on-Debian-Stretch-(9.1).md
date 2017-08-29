This installation doesn't contain MySQL/Mariadb Server installation

It was tested on Debian stretch 64 bits with : 
* Apache : 2.4.25
* MariaDB : 10.1.26-MariaDB-0+deb9u1 
* php : 7.0

# Installing packages
`apt-get install php-pear php-mysql php-mail-mime php-mail libapache2-mod-php gpgv openssh-client git`

# Deploying nSKM files

Choose directory where to install nSKM : /var/www/skm

`cd /var/www`

Clone source code from git

`git clone https://github.com/JGallot/nSKM.git nskm`

If you are behind, run first in a terminal : 

`export HTTPS_PROXY="http://myproxy.domain.net:3128"`

# Create Mysql User
As mysql administrator : 
`CREATE USER 'skm'@'IPADRESSS' IDENTIFIED BY 'skmpassword';`
`GRANT ALL ON skm.* TO skm@IPADRESSS;`
`FLUSH PRIVILEGES;`

# Create the database :
`CREATE DATABASE `skm` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

cd /var/www/nskm/install
mysql -h MYHOST -umysql_admin -pmysql_admin_password -P MARIADB_PORT skm < nskm_creation.sql

# Apache configuration
Create a file **/etc/apache2/conf-available/skm.conf** with the content : 
`Alias /skm/ "/var/www/skm/"`
`<Directory "/var/www/skm/">`
    `Options None`
    `AllowOverride None`
    `Order allow,deny`
    `Allow from all`
`</Directory>`


