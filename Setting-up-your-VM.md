Because this add-on experiment will be aimed at only Windows users, it is best to test the pre-funnelcake and funnelcake builds on a Windows machine. If you do not have a Windows machine, follow the instructions below to install the prerequisites and set-up a Windows VM.

> Note: This assumes that you are setting up the VM on a Mac host machine.

## Prerequisites

You will need the following to get started:

1. [VirtualBox](https://www.virtualbox.org/)
2. [A Windows VM](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/) - I recommend either Windows 7 or 10, and also download the VM as a single zip as apposed to multi-zip.

After you have downloaded, installed, and unzipped the above, you are ready to move onto the next steps.

## Configure VirtualBox

Open up VirtualBox.
Click on `File`, then `Import Appliance`
In the next dialog. Click on the little folder icon on the right, and navigate to the `.ova` file you extracted above.
Select the file, and click `Open`

![](https://d105kas4b86wc3.cloudfront.net/items/3T1y09413R3I181X1p2Y/Screen%20Shot%202017-04-10%20at%2012.38.15.png?v=8979f384)

Next, click `Continue`, and then `Import`, and wait for the import process to complete.

![](https://d105kas4b86wc3.cloudfront.net/items/410A160U3a1L3p2R391C/Screen%20Shot%202017-04-10%20at%2012.41.18.png?v=594c6bb0)

Once the process completes, select it in the left hand pane of VirtualBox, and click on `Settings`.

![](https://d105kas4b86wc3.cloudfront.net/items/3S2Q3w1Z3L03471Y363M/Screen%20Shot%202017-04-10%20at%2012.43.18.png?v=07c71ccd)

In the resulting dialog(see above), click on `Advanced`, and ensure that both `Shared clipboard`, as well as `Drag 'n Drop` is set to bidirectional. Next, click on `Display` and give as much `Video Memory` as you are able.

![](https://d105kas4b86wc3.cloudfront.net/items/1J150N0C451F3K0Z2L1f/Screen%20Shot%202017-04-10%20at%2012.45.58.png?v=6771a1a1)

Finally, click on `Shared Folders`. Click on the folder icon with the plus on the right hand side of the dialog. Here you want to select the folder where you saved your XPI file, as well as any other folders you may wish to access from the VM.

Once you are done with the above, click `Ok`

You are now ready to start-up the VM. Click on the big green arrow. The Windows VM will load up and start to boot into Windows. Should you be presented with a login screen, the username and password for all VM instances is:

IEUser, Passw0rd!

## Installing Firefox Developer Edition

Once the virtual machine has launched and you are logged into Windows, open up Internet Explorer and go to:
[https://www.mozilla.org/en-US/firefox/developer/](https://www.mozilla.org/en-US/firefox/developer/all/)

Download, and install the above. Once you are done, you can move onto the steps for [installing the XPI, and configuring Firefox here](https://github.com/mozilla/onboard/wiki).

Note: Once you have completed a test session/scenario, you need to follow the cleanup steps before starting you next sessions. This ensures that each test session starts fresh, without retaining any left over settings, storage etc. from previous sessions.