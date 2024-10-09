The services will be hosted on Google Cloud.

# Creating a new project in Google Cloud

## Access the Console

Log into the [[Google Cloud|https://cloud.google.com]].

Access the [[Google Cloud Platform Console|https://console.cloud.google.com/]]

## Create the project

Navigate to [[New Project|https://console.cloud.google.com/projectcreate]]

## Create a virtual machine

Navigate to the [[Marketplace|https://console.cloud.google.com/marketplace]] and search for LAMP Stack.

Select LAMP Stack, by Google Click to Deploy.

Click **Launch**.

Set the following parameters:

* Series: E2
* Machine type: e2-micro

Click **Deploy**.

# Upgrade to PHP 8.2

## Add PPA for PHP 8.2

```
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

## Install PHP 8.2 for Apache

```
sudo apt install php8.2
```

## Install PHP 8.2 Extensions

```
sudo apt install php8.2-common php8.2-mysql php8.2-xml php8.2-xmlrpc php8.2-curl php8.2-gd php8.2-imagick php8.2-cli php8.2-dev php8.2-imap php8.2-mbstring php8.2-opcache php8.2-soap php8.2-zip php8.2-intl -y
```

## Check PHP version

```
php -v
```

## Enable PHP 8.2 for Apache

```
sudo a2dismod php7.4
sudo a2enmod php8.2
sudo service apache2 restart
```

## Uninstall the old php version

```
sudo apt-get purge php7.*
```

# Fix error 500 in phpmyadmin

Using PHP 8.2 may give the following error:
`Error in processing request
Error code: 500
Error text: Internal Server Error (rejected)
It seems that the connection to server has been lost. Please check your network connectivity and server status.`

## Download an up-to-date phpMyAdmin

```
apt --yes install php-mbstring php8.2-gettext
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

# Set up the DNS

Create the following Custom Records in your Domain provider:

## Record 1
* Host name: example.com
* Type: A
* Data: STATIC_EXTERNAL_IP_ADDRESS

## Record 2
* Host name: www
* Type: CNAME
* Data: example.com.

# Install SSL Certificates

## Enable HTTPS for Google Cloud VM

Open Google Compute Engine Instance and Select Edit to enable HTTPS traffic.

This will create firewall rule to open port 443 on compute instance and facilitate serving of HTTPS request after certificate installation.

## SSH Google Cloud VM

SSH to cloud vm from from your local machine.

## Backup Apache Configuration Files

```
mkdir /tmp/apache_config_backup/
cp -r /etc/apache2/* /tmp/apache_config_backup/
```

## Install Certbot Client

We have created VM instance with Debian OS and will use following commands to install certbot client. However if you have some other OS for your VM then please follow instructions at https://certbot.eff.org to install certbot. 

```
sudo apt-get install python-certbot-apache -t stretch-backports
```

## Install Certificates with Certbot for Apache

Make sure no .htaccess in the root dir is redirecting the domains to another directory.

```
sudo certbot --authenticator webroot --installer apache
```

## Reinstall or add other domains
```
certbot --expand -d example.com -d example2.ocm -d example3.com ... -d example-n.com
```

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

# Uploading files through FTP

## Download and install PuTTY

## Create a private and public key

Run PuTTY Key Generator (PuTTYgen) and click **Generate**

The Key comment will be the FTP username.

Save the private key as it will be used to access the host.

## Setup the SSH

Navigate to [[Settings > Metadata|https://console.cloud.google.com/compute/metadata]].

Click **SSH Keys**.

Click **Edit**.

Click **Add item**.

Copy the public key from PuTTYgen, paste it in the text box and click **Save**.

## Accessing the FTP through FileZilla

Run FileZilla.

Navigate to Edit > Settings > Connection > SFTP, click **Add key file..**, select the private key file generated by PuTTYgen and click **OK**.

Quickconnect with the following parameters:

* Host: sftp://STATIC_EXTERNAL_IP_ADDRESS
* Username: KEY_COMMENT_FROM_PUTTYGEN

Navigate to /var/www/html/

## Setup permissions to write to /var/www/html/

sudo chown -R rsa-key-20220124 /var/www/html/

# Fix MySQL Error 1364: Field doesn't have a default values

```
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

After [mysqld] add this line: 

```
sql_mode = 'NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION'
```

# Set up a send mail server

Install an SMTP server such as Postfix or Exim. In this example, we will use Postfix.

```
sudo apt-get update
sudo apt-get install postfix
```

During the installation process, you will be asked to choose a general type of mail configuration. Select "Internet Site", and enter your fully qualified domain name (FQDN) when prompted.

Edit the Postfix configuration file /etc/postfix/main.cf and make the following changes:
```
sudo nano /etc/postfix/main.cf
```

```
# Set the hostname of your machine
myhostname = yourdomain.com

# Set the domain name of your machine
mydomain = yourdomain.com

# Set the relayhost to your own SMTP server
relayhost = your-smtp-server-hostname-or-ip-address

# Enable SMTP authentication
smtp_sasl_auth_enable = yes

# Set the username and password for your SMTP server
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous

# Enable TLS encryption
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
```

Create the /etc/postfix/sasl_passwd file and add the following line:
```
your-smtp-server-hostname-or-ip-address    your-smtp-server-username:your-smtp-server-password
```

Replace your-smtp-server-hostname-or-ip-address, your-smtp-server-username, and your-smtp-server-password with your SMTP server's information.

Hash the sasl_passwd file using the following command:
```
sudo postmap /etc/postfix/sasl_passwd
```

Restart Postfix to apply the changes:
```
sudo systemctl restart postfix
```

Open the necessary firewall ports (e.g. port 25 for SMTP) to allow incoming and outgoing mail traffic.
```
sudo ufw allow 25
```

Note: Make sure that your ISP allows outgoing SMTP traffic on port 25. If not, use a different port instead.

Test your SMTP server by sending a test email:
```
echo "This is a test email." | mail -s "Test email" recipient-email-address
```

Replace recipient-email-address with the email address you want to send the test email to.

# Change upload_max_filesize

Open the php.ini in nano:
```
sudo nano /etc/php/8.2/apache2/php.ini
```

Press CTRL+W and search for upload_max_filesize.

Edit the value, press CTRL+O to save the file and CTRL+X to close.
```
; Maximum allowed size for uploaded files.
; https://php.net/upload-max-filesize
upload_max_filesize=128M
```

Restart apache to apply the changes:
```
sudo service apache2 restart
```

# Set Up Python, Flask, and Virtual Environment

This section will guide you through setting up Python and Flask, creating necessary directories, and managing your Flask app inside a virtual environment.

## Install Python 3 and Pip

If Python 3 and Pip (Python’s package manager) are not installed on your virtual machine, use the following commands to install them:

```
sudo apt update sudo apt install python3 python3-pip
```

## Create a Directory for Your Flask App

Navigate to `/var/www/` and create a new directory for your Flask app. For example, if you're setting up a Flask app for **stockastic-ai**, use the following commands:

```
cd /var/www/ sudo mkdir python-webservice 
sudo mkdir python-webservice/stockastic-ai 
cd python-webservice/stockastic-ai
```

## Set Up a Python Virtual Environment

To keep your Python packages and dependencies isolated for each project, it's recommended to use a virtual environment. Install the `venv` module if it's not already available:

```
sudo apt install python3-venv
```

Now create and activate the virtual environment inside the `stockastic-ai` directory:

```
python3 -m venv venv source venv/bin/activate
```


After running the above command, your shell prompt should change, indicating that you’re now working inside the virtual environment.

## Install Flask in the Virtual Environment

With the virtual environment activated, install Flask using `pip`:

```
pip install Flask
```

## Create a Simple Flask App

```

Add the following code to `app.py` to create a simple Flask app:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/')
def index():
    return jsonify({'message': 'Welcome to Stockastic-AI!'})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## Test Your Flask App

To test your Flask app, make sure you’re still in the virtual environment and then run:

```
python app.py
```

You should see output indicating that the Flask app is running on http://0.0.0.0:5000/.

## Running Flask in the Background
To keep your Flask app running in the background, you can use nohup:

```
nohup python app.py &
```