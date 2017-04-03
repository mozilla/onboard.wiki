Welcome to the onboard wiki!

Below are the initial docs that will allow you to test the onboard experiment.

## Get all the things

1. [Download the XPI](https://github.com/mozilla/onboard/releases/tag/v1.0.0-beta)
2. Ensure that you have the latest version of [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) installed.

## Configure DevEdition

1. Open up the Firefox DevEdition browser. You are going to want to do this from the terminal so
1.1 First launch the Terminal app
1.2 On the command line type `/Applications/FirefoxDeveloperEdition.app/Contents/MacOS/firefox --profileManager`
1.3 This will launch the Profile Manager dialog window
1.4 Click on `Create Profile`
1.5 Click `Continue` on the following dialog
1.6 Give the profile a name, something like `onboardTesting`
1.7 Click on `Done`
1.8 Make sure the new profile is highlighted
1.9 Click `Start Firefox Developer Edition`
2. In the address bar type `about:config`
3. If prompted, click the button stating that you will be a good boy/girl 😄 
4. On the resulting page, in the search field, type `xpinstall.signatures.required`
5. Double click on the entry and it's value should change to false.

## Install the Add-On

Now we are ready to install the XPI

1. Locate the XPI file you downloaded.
2. With developer edition running, simply drag and drop the XPI onto the browser window
3. You will be prompted to install the add-on. Click on install.
4. The browser should confirm that the add-on is successfully installed.

## Bugs

If you find an issue, please [file an issue](https://github.com/mozilla/onboard/issues/new). Thank you.

