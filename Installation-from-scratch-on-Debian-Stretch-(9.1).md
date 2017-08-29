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

##Create protection key

In order for the LAMP server to be able to push ssh keys to all servers, its public key needs to be uploaded on all 'client' servers.

In order to do that : 
* Add the LAMP public key (/var/www/.ssh/id_rsa.pub for www-data apache user on Debian) to the root /root/.ssh/authorized_keys2 file of the 'client' server.

That there is a HUGE security risk in doing that.
If somebody gets access on the LAMP server, it gets access to all servers. Therefore, the private key of the LAMP user needs to be encrypted.
Pgp is used to encrypt the /var/www/.ssh/id_rsa.pub/id_rsa file.


Become www-data user : 
`su - www-data -s /bin/sh`

Create SSH Keys for LAMP server : 
`ssh-keygen -t rsa -b 4096 -C "apache-skm@mydomain.net"`

Enter file in which to save the key  : /var/www/.ssh/id_rsa 
Don't put passphrases

`exit`

For better entropy, we will use rnpg : 
`apt-get install rng-tools`
`rngd -r /dev/urandom`

Create a new gpg key for www-data user : 

`gpg --homedir /var/www --gen-key`

Give Apache-skm as Real Name
Give email address like apache-skm@mydomain.com
Confirm by pressing O (Okay)
Give passphrase twice (not simple and keep in mind, and Don't loose the password)

`chown www-data /var/www/.ssh /var/www/.gnupg`

Encrypt SSH private Key with Gpg key 
gpg --homedir /var/www -r Apache-skm --encrypt /var/www/.ssh/id_rsa  

The file /var/www/.ssh/id_rsa.gpg is generated

Delete the SSH private Key file : 
`rm /var/www/.ssh/id_rsa`

Correct access mod : 
chown www-data /var/www/.ssh/id_rsa.gpg
chmod 600 /var/www/.ssh/id_rsa

Insert in mYSQL table the password which was used to crypt SSH private key : 
INSERT INTO security(`password`) values (MD5('mypassword'));

Once it is encrypted, you need to update the security table of skm in the database.
Generate password_md5_format : 
echo "mygpgpassword" | md5sum

On MySQL : 
mysql -h MYHOST -umysql_admin -pmysql_admin_password -P MARIADB_PORT nskm -e "INSERT INTO security(`password`) values ('password_md5_format');"

you can also use phpmyadmin to add this value 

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


