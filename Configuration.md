Configuration of nSKM must be in config.inc.php

# Default configuration

// mysql connection data
//  default: localhost
$mysql_host = "localhost";
//  default: skmadmin
$mysql_user = "skmadmin";
//  default: demo
$mysql_pass = "demo";
//  default: skm
$mysql_db = "skm";

// home directory of the webserver user, containing .ssh directory etc.
// no trailing slash required
// example: $home_of_webserver_account = "/var/www";
$home_of_webserver_account = "/var/empty";
$gpgbin = "/usr/bin/gpg";
$admin_email = "youremail@yourdomain.com";

// Configuration for ssh connection
// sudouser is the name of the remote unix account used to manage ssh keys.
$sudousr = "badboy";

// Send mail while deploying ? (0=no send / 1=send)
$SKM_SEND_MAIL = 1;

// Default Message adding at the top of authorized_keys
$SKM_AUTH_MSG="######### Do not modify, modifications will be erased ##########";

// GLPI STyle information ?
$SKM_GLPI=0;

// Number of results by page
$SKM_NB_RESULTS_PER_PAGES=20;


# Synchronization configuration

Actually synchronization works only with foreman (tested with version 1.2.1)

Initializing the variable $SKM_REPO_URL activate this option : a link appears in hosts menu.
 
$SKM_REPO_URL='http://myforeman.mydomain.com';

$SKM_REPO_USER='XXXXXXXX';

$SKM_REPO_PASS='YYYYYYYY';

$SKM_REPO_TYPE=1;` 