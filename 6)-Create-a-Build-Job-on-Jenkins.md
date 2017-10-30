## How to create an automated build job on Jenkins

* Click `New Item`
  * Enter a name for your build job.
  * Click `Freestyle project`
  * Click `OK`

* Check `GitHub Project`
* Enter the project URL (the https web address of your repository on GitHub)
* Under `Source Code Management`, select `git`.
  * In repository URL, enter the URL you would use to clone the repo (you can get this from the `Clone or Download` dropdown on the GitHub page for your repo. Make sure `Clone with SSH` is selected, and then click the `Copy to Clipboard` icon.)
  * Under credentials, select the GitHub credentials you entered earlier as part of your Jenkins setup.
* Under `Build Triggers` check build periodically.
  * For the `Schedule` enter `@midnight`
    * There are many other options for triggering build jobs.  For this example, we're simply making it build nightly.
* Under `Build` click `Add Build Step -> Execute Shell`
  * In the `Command` section, enter:
```
cd path_to_your_project_subfolder
./build.sh
``` 
For consistency, you should always call your build script `build.sh`, and all it should do is just `make` the `Makefile` in the project folder to compile your code (if necessary) and then `make` the `Makefile` in the debian subfolder to create a debian package to install your executable code.
* Under `Post-build Actions` select `Archive the artifacts` (This assumes your build creates a debian package)
  * In `Files to archive` enter:
```
path_to_your_project_subfolder/debian/*.deb
```
* Click `Save`

* Now, trigger the build job manually to verify that it actually will build.
  * Click the link for your job.
  * Click `Build Now`
    * If successful, the build history should show a new build number, and a blue dot next to it.
    * If the build failed, it will show a red dot next to the new build number.
      * Click the red dot to see console output log from the build attempt, then fix whatever went wrong and retry.

* If manual build was successful, your new build job should automatically build each night somewhere between midnight and 3AM.  

* Next time you create a build job, if it's going to be mostly similar to one you created previously, you can save some time by using the `Copy from` option when you create a new build job. Enter the name of the job to copy from, and then just change the fields that differ.