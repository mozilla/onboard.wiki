Once you have completed a test session using the Windows virtual machine, you need to do some cleanup before your next testing session. Below are the steps to follow.

* Close all running versions of Firefox in the virtual machine.
* Uninstall Firefox ([Uninstall in Windows 10](http://www.pcworld.com/article/2954296/windows/how-to-uninstall-programs-and-apps-in-windows-10.html) - [Uninstall in Windows 7](http://www.wikihow.com/Remove-Programs-%28Windows-7%29))
* Once the uninstall completes, open up the Windows File Explorer ([Windows 10](http://www.digitalcitizen.life/9-ways-open-file-explorer-windows-10) - [Windows 7](https://answers.microsoft.com/en-us/windows/forum/windows_7-files/where-is-windows-explorer-in-windows-7/27b3d85f-5b38-4e4a-86cd-8938e42a76d8))
* Navigate to Users/IEUser/
* Enable the `Show hidden files and folders` option ([Windows 10 - Windows 7](https://support.microsoft.com/en-us/help/14201/windows-show-hidden-files))
* You should now see a folder called `AppData`
* Navigate into the folder and then into the folder `Local`
* Here you will see a folder called `Mozilla`, right click and delete
* Next, go into the `LocalLow`, find and delete the `Mozilla` folder
* Go back up to `AppData`, the into `Roaming`, find and delete the `Mozilla` folder
* close the File explorer, and for good measure
* Go ahead and clean out your Recycle bin

And you are done!

When you wish to start your next test session, install Firefox Developer Edition, and follow the [instructions to configure Firefox, and install the XPI here](https://github.com/mozilla/onboard/wiki).