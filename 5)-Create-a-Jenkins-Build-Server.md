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

