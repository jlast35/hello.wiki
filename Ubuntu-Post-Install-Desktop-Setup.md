##  Ubuntu Post-Install Desktop Setup

### Log in
* Start your Ubuntu VM
* Log in with your password.

### Clean up your launch bar (the icon bar on the left).
  * To remove an icon from the launcher, right-click the icon, and click `Unlock from Launcher`.  
    * Remove the `Floppy Drive`, `Amazon`, `Ubuntu Software Center`, and the three `LibreOffice` icons from the launch bar.

### Put a command prompt terminal shortcut on the launch bar.
* Type `Ctrl+Alt+T` to bring up a terminal window with a Linux command prompt.
  * A command prompt icon should also appear in the launch bar when you do this.
  * Right click the command prompt icon in the launcher and select `Lock to Launcher`.
  * Now you have an easy way to get to the command prompt quickly even if you forget the keyboard shortcut.

### Update your OS software.
* Click the `Software Updater` icon on the launch bar if present (looks like an A with circling arrows).
  * Click `Install Now` if there are software updates that need to be installed.
    * If authentication is required for installation, enter your password.
    * If the VM needs to be restarted to complete software installation, click to allow the VM to be restarted.

### Modify your system settings.
* Click the `System Settings` icon on the launch bar. (Looks like a gear and wrench.)
  * Click `Brightness & Lock`
    * Set `Turn screen off when inactive for:` to `Never`
    * Switch the screen `Lock` setting to `OFF`
    * Uncheck `Require my password when waking from suspend` - you're running a VM, so this is redundant.
  * Click `Time & Date`
    * Enter the correct location for your time zone.
    * Click the `Clock` tab.
      * Check `Weekday`
      * Check `Time in other locations` then click `Choose Locations...`
        * Add any other time zones you also want to see the time when you click on the clock.
  * Click `User Accounts`
    * Click `Unlock` in the upper right corner, and enter your password.
    * Switch `Automatic Login` to ON. (Again, you are running on a VM, so this is redundant.)
    * Click `Lock` in the upper right corner.
