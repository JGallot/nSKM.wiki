## Prerequisites
nSKM needs following elements to work :
* Apache >= 2.2
* php >= 5.4
* PEAR mail
* PEAR mail mime
* Mysql >= 5
* openssh-client
* gpgv

# Installation from scratch on Debian Wheezy
This installation doesn't contain MySQL Server installation
 
## Installing packages
``` apt-get install php-pear php5-mysql php-mail-mimedecode php-mail-mime php-mail libapache2-mod-php5 gpgv openssh-client ```

## Deploying nSKM files
Choose directory where to install nSKM (ex : /var/www/skm)

Clone repository 
```cd /var/www
git clone skm```
cd skm

## Install database
Installation SQL script is in install directory
Upgrade SQL scripts are in install/upgrades directory

Populate nSKM database thanks to this command :
```mysql -u my_admin_user -p my_admin_user_password < install/skm_creation.sql ```
## Create and reference nSKM principal Key

## Apache Configuration

## Test configuration
