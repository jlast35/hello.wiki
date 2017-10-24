## Setup Linux Command-Line Access to GitHub

### Pre-requisites:
* Have Ubuntu installed either as your primary OS or running on a VM
* Have a web browser such as Firefox or Google Chrome installed
* Be able to access the Linux command prompt
* Know how to edit a file using `vim`

----

### Create a GitHub user account (if you don't already have one.) 
(User accounts do not belong to organizations. You can join or leave as many organizations as you want, your account remains yours.)  

**No self-respecting software developer should be without a `GitHub` account or not know how to use `git`. Period.**  

Instructions for how to create a new GitHub user account:  
https://git-scm.com/book/en/v2/GitHub-Account-Setup-and-Configuration

----

### Login to Ubuntu

### Update your `apt` repository links
`sudo apt-get update`

### Install the following:
```
sudo apt-get -y install vim
sudo apt-get -y install git
sudo apt-get -y install ssh
sudo apt-get -y install keychain

# Needed for creating Debian packages that can install files to paths requiring root access
sudo apt-get -y install fakeroot

# Additional useful tools
sudo apt-get -y install pcregrep
sudo apt-get -y install screen
```

----

### Setup an SSH key for GitHub remote user authentication
If you don't already have an SSH key for GitHub authentication, set that up now.  
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#platform-linux  

Basically, the instructions from the website are:  
#### Generate a new SSH key for GitHub if you don't already have one.
```
ssh-keygen -t rsa -b 4096 -C "your_label_for_this_key_here"
# Just hit enter to accept defaults on all options...

# Now make sure you have the right file permissions for your keys:
chmod 600 ~/.ssh/*

```

#### Add your new SSH key to your GitHub account
`cat` the contents of the public key:  
`cat ~/.ssh/id_rsa.pub`  

Copy the key's text to clipboard.  
Go to https://github.com/settings/keys  
Click `New SSH Key`  
Enter a name for your key then paste your key's text into the form.  
GitHub will ask you to re-enter your password for confirmation  

#### Update your `.bashrc`
Update your `.bashrc` to auto-add your key to ssh-agent for use each time you open a terminal:  
`vim ~/.bashrc`  

Add the following lines at the end of your `.bashrc`:
```
ssh-agent -s &> /dev/null
ssh-add ~/.ssh/id_rsa &> /dev/null
```
Save, exit, and source your `.bashrc`  
`source ~/.bashrc`

#### Update your `.gitconfig`:
```
vim ~/.gitconfig
```
Add the following lines to your `.gitconfig`:
```
[user]
        email = your_email_address@wherever.com
        name = Your Name
[push]
        default = simple
[core]
        editor = vim
[merge]
        tool = vimdiff
        conflictstyle = diff3
[mergetool]
        prompt = false
[credential]
        helper = cache --timeout 86400
```

Make sure the file permissions are correct:
```
chmod 600 ~/.gitconfig
```

----

### Test remote command-line authentication to GitHub
```
ssh git@github.com
```
If successful, you should see output similar to the following:
```
Hi _your-GitHub-user-name_! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
```

**Congratulations!**  
You are now setup to work with command-line `git` to interact with (clone, push, pull, etc) remote repositories hosted on GitHub!