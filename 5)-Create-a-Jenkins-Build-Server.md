## How to Create a Jenkins Build Server

### Install Java 8
First, you will note from https://pkg.jenkins.io/debian/ that current Jenkins versions specifically require Java 8, and are not compatible with either Java 7 or Java 9.  
You will also note that Java 8 is not included in the Ubuntu 14 distribution, so you will have to install it from a PPA (Personal Package Archive) using `apt-add-repository` which is not installed by default, and is not clear what package you would even have to install to get it from.

#### Install this to get `apt-add-repository`:
```
sudo apt-get install -y software-properties-common
```

#### Add Oracle's PPA to `apt`:
```
sudo add-apt-repository ppa:webupd8team/java
# Hit enter. (This will add Oracle's public key to your `gpg` key ring so `apt` can verify the signed packages.)
sudo apt-get update
```

#### Install `oracle-java8-installer`:
```
sudo apt-get -y install oracle-java8-installer
# Hit enter.
# Hit left arrow to select <Yes>, then hit enter.
```

#### Verify that Java 8 is installed properly.
```
java -version
```
You should see something like:
```
java version "1.8.0_151"
Java(TM) SE Runtime Environment (build 1.8.0_151-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.151-b12, mixed mode)
```
(Yes, v1.8.0 is Java 8) Now you have Java 8 installed.  

**Note:** You will also need to install Java 8 on any other machines you want Jenkins to use as a build slave.

----

### Install Jenkins

#### Add the Jenkins repository key to your `gpg` key ring
We are going to use Jenkins' LTS stable release repo here.
```
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
```

#### Add the Jenkins repository location to your `apt` sources list.
```
sudo sh -c 'echo "deb https://pkg.jenkins.io/debian-stable binary/" > /etc/apt/sources.list.d/jenkins.list'
```

#### Update your local `apt` package index and install Jenkins
```
sudo apt-get update
sudo apt-get -y install jenkins
```

----

### Initial Setup and Configuration of Jenkins

The Jenkins server starts running (on port 8080 by default) immediately after installation.  
To interface with it, open a web browser, and go to:  
```
http://<your_Jenkins_server_ip>:8080
```
The first time you go to this page after installation, it will ask you for the initial admin password.  

If you attempt to type anything into the Jenkins "administrator password" field in your browser to unlock Jenkins, you will immediately note that your browser warns you against entering login information because **your connection to this site is not secure**.  This is because you have not yet configured Jenkins to use HTTPS and have not installed or configured an SSL/TLS trust certificate on your server.  

So, we need to set that up before proceeding.  

How to configure Apache and generate *self-signed* SSL/TLS certificates:  
https://mensfeld.pl/2013/06/jenkins-behind-apache-with-https-proxy-pass-with-ssl/ 

```
sudo mkdir -p /etc/apache2/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/jenkins.key -out /etc/apache2/ssl/jenkins.crt
``` 

**NOTE:** Your browser will complain that the certificate is self-signed, but since we are just using this on an internal network, we're not going to go through the hassle of getting and setting up a CA signed certificate (which you would normally need to pay for and requires you to have a publicly accessible domain name) - we're just going to tell the browser that we trust our own certificate and just add a security exception for this site.  Your SSL encrypted connection will still work fine - you just won't have a CA signature to verify your identity.  If you really need to make your site publicly accessible and stronger site authenticity verification is required, then you would have to go through all that extra hassle.

### Configure Apache to use HTTPS for your Jenkins site
`sudo vim /etc/apache2/sites-available/jenkins.conf`
```
VirtualHost *:80>
  ServerAdmin your_email_address
  ServerName your_server_name.your_company.com
  ServerAlias your_server_name

  RewriteEngine on
  ReWriteCond %{SERVER_PORT} !^443$
  RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>

<VirtualHost *:443>
        ServerAdmin your_email_address
        ServerName your_server_name.your_company.com
        ServerAlias your_server_name

        SSLEngine On
        SSLCertificateFile    /etc/apache2/ssl/jenkins.crt
        SSLCertificateKeyFile /etc/apache2/ssl/jenkins.key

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
        ProxyPass /apt/ !
        ProxyPass / http://localhost:8080/ nocanon
        AllowEncodedSlashes NoDecode
</VirtualHost>
```
```
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod rewrite
sudo a2enmod ssl

sudo a2ensite jenkins
sudo service apache2 restart
```

Now go enter the following in your browser's address bar (I'm assuming Firefox for this wiki):  
```
https://<your_ip_address>
```

You should see a page warning that the site is not secure.  
* Click `Advanced`  
It should say that our security certificate is not trusted because it is self-signed.  
* Click `Add Exception...`  
You should see a dialog box with the following warnings:  
**Wrong site** - the domain listed on the certificate does not resolve to the site's IP address - we did not buy or register the domain name yet, so it is not publicly visible.  
**Unknown identity** - our certificate is not signed by a trusted authority - it is self signed.  
* Click `Confirm Security Exception`.

So, at least now, you will be able to authenticate over an SSL encrypted connection, but if you plan to run a commercial site or business, you will need to resolve the problems mentioned by purchasing a registered domain name from an Internet hosting company and a signed SSL certificate from a trusted CA provider.  

Finally, back to Jenkins first time login...  
You should now notice in the address bar a green lock indicating the connection is encrypted, and a yellow triangle with an exclamation mark indicating that you have allowed a security exception for this site.  
On the server machine:
```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
On the Web browser:  
Enter the admin password you got from the command you just ran.  

Jenkins should now be unlocked and a "Customize Jenkins" page should appear.  

Unless you have specific plugin requirements (you can always add/remove plugins later), we're just going to go with the default option and click `Install Suggested Plugins`  

After it finishes installing plugins, it will present you with a form to enter information to setup the administrator account.  Fill in the form and click `Save and Finish`  It should tell you setup is complete. Click `Start using Jenkins`  

You now have a Jenkins automated build server setup. Now you just need to do any additional customization and configuration you may want, and start populating Jenkins with build jobs.  

Since you will want those jobs to build from your code on GitHub, you need to make it so that Jenkins can access your repository using SSH access to GitHub.  

### Add your GitHub credentials to Jenkins
This requires a couple of things...  
* On the server, copy your GitHub SSH key from your user folder (/home/_your_user_name/.ssh/) to the Jenkins user folder (/var/lib/jenkins/.ssh/) so that it will be available to Jenkins for authentication to GitHub.
* Add the credential to Jenkins
  * In your browser, in Jenkins, click on `Credentials -> System -> Global credentials (unrestricted) -> Add Credentials`
    * In the `Kind` dropdown, select `SSH Username with private key`
    * In `Username` enter your GitHub username 
      * You may want to use a separate automation/IT GitHub account if you are creating a build server for an organization so that when you leave that organization, the keys required for the organization's build jobs don't also get revoked as part of your account when you leave.
    * In `Private Key` select the radio button `From the Jenkins master ~/.ssh`
    * Since this is a build automation key, it should be one without a `Passphrase`, so leave that blank.
    * Leave the `ID` field blank.
    * Enter a `Description` if you want to.
    * Click `OK`