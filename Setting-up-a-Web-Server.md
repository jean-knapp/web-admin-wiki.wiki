The services will be hosted on Google Cloud.

# Creating a new project in Google Cloud

Log into the [[Google Cloud|https://cloud.google.com]].

Access the [[Google Cloud Platform Console|https://console.cloud.google.com/]]

On the top left corner, at the toolbar, create a new project.

# Upgrade to PHP 8.0

## Add PPA for PHP 8.0

```
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

## Install PHP 8.0 for Apache

```
sudo apt install php8.0
```

## Install PHP 8.0 Extensions

```
sudo apt install php8.0-common php8.0-mysql php8.0-xml php8.0-xmlrpc php8.0-curl php8.0-gd php8.0-imagick php8.0-cli php8.0-dev php8.0-imap php8.0-mbstring php8.0-opcache php8.0-soap php8.0-zip php8.0-intl -y
```

## Check PHP version

```
php -v
```

## Enable PHP 8.0 for Apache

```
sudo a2dismod php7.4
sudo a2enmod php8.0
sudo service apache2 restart
```

# Fix error 500 in phpmyadmin

Using PHP 8.0 may give the following error:
`Error in processing request
Error code: 500
Error text: Internal Server Error (rejected)
It seems that the connection to server has been lost. Please check your network connectivity and server status.`

## Download an up-to-date phpMyAdmin

```
apt --yes install php-mbstring php8.0-gettext
apt --yes purge phpmyadmin
rm -rf /usr/share/phpmyadmin
mkdir /usr/share/phpmyadmin
cd /tmp
wget https://files.phpmyadmin.net/phpMyAdmin/5.1.2/phpMyAdmin-5.1.2-all-languages.zip
unzip /tmp/phpMyAdmin-5.1.2-all-languages.zip
cp -a /tmp/phpMyAdmin-5.1.2-all-languages/* /usr/share/phpmyadmin
rm -rf /tmp/phpMyAdmin-5.1.2-all-languages.zip
rm -rf /tmp/phpMyAdmin-5.1.2-all-languages/
```

## Delete the old phpMyAdmin version

```
rm -rf /opt/c2d/downloads/phpmyadmin
rm /var/www/html/phpmyadmin
```

## Create a symlink for the new phpMyAdmin version

```
ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
```

# Set a Static External IP address

On Google Cloud, navigate to Compute Engine > VM Instances.

Edit the VM Instance.

Expand networking and, under External IP, add a Static IP address.

# Allow external access to MySql

## Setup a Firewall rule

On Google Cloud, on the side menu, navigate to Networking > VPK Network > Firewall.

Create a new Firewall rule with the following parameters:

Targets: All instances in the network
Source IPv4 ranges: 0.0.0.0/0
Protocols and ports: tcp 3306

## Create an user account in MySql

Access the phpmyadmin.

Navigate to User Accounts and add a new user account with the following parameters:

Host name: %

Global privileges: Data (SELECT, INSERT, UPDATE, DELETE, FILE)

## Configure MySql

```
sudo su
nano /etc/mysql/my.cnf
```

Change the following to:

```
bind-address = 0.0.0.0
```

```
#skip-networking
```
Alternatively, if skip-networking is not available in the file, execute the following:

```
sudo service mysql stop
sudo mysqld_safe --skip_networking=0
sudo service mysql start
```