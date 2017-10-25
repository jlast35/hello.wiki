## How to Create a Local Netork Apt Repository Using `reprepro`

### You will need: 
* A machine or VM  running Ubuntu 14 (instructions may vary for later versions) to act as server to host your `apt` package repo.
* A separate machine or VM to act as a client to test package download and installation from your `apt` package repo server.
* A local area network connecting the server and client machines.
* `sudo` access to both machines
* Access to restart the server machine.

**DISCLAIMER: The following process may expose your network to security vulnerabilities.   
Use at your own risk!**  

### On the server:

----

### Set your machine's `hostname`
* Make sure your server hostname is setup properly with a fully-qualified domain name.
  * (This is important so that apache2 does not complain later on startup after installation)
* Update `/etc/hosts`
```
sudo vim /etc/hosts
# Delete the line containing "127.0.1.1 ubuntu" and put the following in its place:
# 127.0.1.1	your_new_server_name.your_domain.com your_new_server_name
# Save and exit
```
* Update `/etc/hostname`
```
sudo vim /etc/hostname
# delete the line containing "ubuntu" and put the following in its place:
# your_new_server_name
# save and exit
```

* Restart your Ubuntu VM

Now, when you open a terminal window, your prompt should display as:  
`your_user_name@your_new_server_name:~$`

----

### Create a `gpg` key
This key pair will be used by `reprepro` to cryptographically sign and verify your `Apt` packages.   
It allows the client to verify the downloaded package came from a trusted source without tampering.  

**Note:** It is important that you run the next command ON the computer hosting the apt repository, AS the user that will sign the packages.  
```
gpg --gen-key
# Hit Enter (default is RSA)
# Hit Enter (default is 2048)
# Hit Enter (default is key never expires)
# Input First_name Last_name 
# Input your email address
# Do NOT input a comment even though the in-script example suggests one.
# Type O
# Enter a passphrase   
# NOTE: If you plan to use this key for automation just leave the passphrase blank and hit enter
# Re-enter your passphrase to confirm.

# Move your mouse a lot and hit a bunch of random keys on your computer 
# (yes, you actually need to do this for about a minute for the algorithm to work) 
# until the script informs you it has enough entropy to generate a sufficiently random large prime number for your key. 
# It should eventually tell you it created the key.
# If this is the first such key you have created for this user, it will automatically be set as their default key.
```
Private and public keys will be created and added to key rings in `~/.gnupg`  

----

## Install a local `Apache` Web server
* This allows other machines on your network to browse the `apt` repo on this server.  It also allows `apt` to be configured to be able to get files hosted on this site.
  * (This is also required if you want to setup a remote web-accessible `Jenkins` server)  
`sudo apt-get -y install apache2`

### Add and enable your `apt` repo server site
```
sudo vim /etc/apache2/sites-available/content.conf
#------------------------------------------------------
<VirtualHost *:80>
        ServerAdmin your_email_address
        ServerName your_server_name.your_comapany.com
        ServerAlias your_server_name

        DocumentRoot /var/www/repos
        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        ProxyRequests Off
        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>
        ProxyPreserveHost on
        ProxyPass /repos/ !
        AllowEncodedSlashes NoDecode
</VirtualHost>
#------------------------------------------------
```

```
sudo a2enmod proxy
sudo a2ensite content
sudo service apache2 restart
```
In any live environment, you'd want to make sure your site security was much more locked down before making your site publicly accessible like this.

----

## Setup your `apt` repo

### Install `reprepro` 
```
sudo apt-get -y install reprepro
```
`reprepro` is a tool that greatly simplifies setup and management of `apt` repos.  

### Determine the `<key-id>` of the `gpg` key you created earlier.  
Run the following command:  
`gpg --list-keys`

Now, say you have the following output:
```
/home/username/.gnupg/pubring.gpg
-------------------------------
pub   2048R/1234ABCD 2017-10-25
uid                  Your Name <username@domain.com>
sub   2048R/ABCD1234 2017-10-25
```
The `<key-id>` for this key would be: `F2495744`  
If you would just like to use the default `gpg` key, then your `<key-id>` below should just be `yes`

### Configure your `apt` repo
```
sudo mkdir -p /var/www/repos/apt/debian/conf
sudo chown -R your_username:your_username /var/www/repos

vim /var/www/repos/apt/debian/conf/distributions
# Add the following lines:
#-------------------------
Origin: Your company
Label: Your project name
Suite: development
Codename: <release_name>
Architectures: i386 amd64
Components: non-free 
Description: Apt repository for project x
SignWith: <key-id>
#------------------------
```
**NOTE:** `apt-get` will complain later if `i386` and `amd64` are not both available

### Create an options file to make using `reprepro` easier
```
vim /var/www/repos/apt/debian/conf/options
# Add the following lines:
#-------------------------
verbose
basedir /var/www/repos/apt/debian
component non-free
#-------------------------
```

* Update your `~/.bashrc` so you don't have to `cd` to the `basedir` every time you want to add a package to your repo
```
vim ~/.bashrc
# Add the following line:
export REPREPRO_BASE_DIR=/var/www/repos/apt/debian
# Save and exit

source ~/.bashrc
```

* To add a package to your repo:  
```
reprepro includedeb <release_name> <path_to_debian_package>.deb
# angle brackets indicate text to be replaced
# If successful, it will just output "Exporting indices..." and ask you to enter your gpg key passphrase
```
* To see the list of packages in your repo:  
`reprepro list <release_name>`

* To remove a package:  
`reprepro remove <release_name> <basename_of_package_without_version_number_or_.deb_suffix>`

----

Now that you've set your apt repo up locally, you'll want to make sure it is accessible from a client machine.  
Export your public `gpg` key and make it downloadable from your site.  

```
gpg --armor --output content.gpg.key --export <key-id>
mv content.gpg.key /var/www/repos/apt/debian/conf/
```

----

## On the Client Machine:

* Download and add the public key for your new `apt` repo:  
```
wget -O - http://your_server_ip/apt/debian/conf/content.gpg.key|sudo apt-key add -
```

* Add your apt repo server info to `/etc/apt/sources.list.d/`
```
sudo vim /etc/apt/sources.list.d/my_apt_repos.list
#-------------------------------------------------
deb http://your_server_ip/apt/debian current non-free
#---------------------------------------------------
```

### Test package installation from your network `apt` repo:

* Update your apt references  
`sudo apt-get update`

* Install a package from your new repo
`sudo apt-get install hello-world`

* Run your apt-repository-installed hello script to verify that everything worked.  
`hello.sh`  

In this way, you can download, install, and update packages from any properly configured Linux client machine on your network.  
The next logical step in deployment automation would be to automatically configure all client machines on your network to be able to download and install from the network `apt` repository you just set up.
