This installation doesn't contain MySQL Server installation

# Installing packages
`apt-get install php-pear php-mysql php-mail-mime php-mail libapache2-mod-php gpgv openssh-client git`

# Deploying nSKM files

Choose directory where to install nSKM : /var/www/skm

`cd /var/www`

Clone source code from git

`git clone https://github.com/JGallot/nSKM.git nskm`

If you are behind, run first in a terminal : 
`export HTTPS_PROXY="http://myproxy.domain.net:3128"`