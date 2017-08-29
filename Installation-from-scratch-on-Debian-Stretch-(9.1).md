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
`CREATE USER 'nskm'@'IPADRESSS' IDENTIFIED BY 'nskmpassword';`
`GRANT ALL ON nskm.* TO skm@IPADRESSS;`
`FLUSH PRIVILEGES;`

# Create the database :
`CREATE DATABASE `nskm` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

`cd /var/www/nskm/install`

`mysql -h MYHOST -umysql_admin -pmysql_admin_password -P MARIADB_PORT nskm < nskm_creation.sql`

# Apache configuration
Create a file **/etc/apache2/conf-available/nskm.conf** with the content : 
`Alias /nskm/ "/var/www/nskm/"`
`<Directory "/var/www/nskm/">`
    `Options None`
    `AllowOverride None`
    `Order allow,deny`
    `Allow from all`
`</Directory>`

Activate the configuration : 
`a2enconf nskm`
`systemctl reload apache2`

##Create configuration File 
`cd /var/www/nskm/`
`cp config.inc.php.sample config.inc.php`

Modify confic.inc.php in order to put mysql configuration ; see variables : 
* $mysql_host
* $mysql_user
* $mysql_pass
* $mysql_db

Check path for gpg in **$gpgbin** variable

Specify the unix account which will be allowed to update sshKeys on server : 
`$sudousr = "badboy";`

### Configuring mail
Specify if you want to recive mail when deploying keys : 

`$SKM_SEND_MAIL = 1; //0 to disable`

Specify destination of mail : 

`$admin_email = "youremail@yourdomain.com";`

### Host synchronisation Configuration 
