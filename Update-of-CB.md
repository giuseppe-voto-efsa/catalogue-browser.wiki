![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Migration to v1.2.16

**NOTES:**

- **THIS GUIDE IS ONLY INTENDED FOR EXTERNAL INSTALLATIONS.**

- **THIS PROCEDURE IS NEEDED ONLY ONE TIME FOR EXISING INSTALLATION, NEW OR INSTALLATIONS ALREADY UPDATED THROUGH THIS METHOD DO NOT HAVE TO REPEAT IT**

- **THIS PROCEDURE MIGHT REQUIRE ADMINISTRATOR RIGHTS DEPENDING ON YOUR SYSTEM/TOOL CONFIGURATION.** 

This new version of Catalogue Browser updates the requirements to run the application.

To properly install the new version some extra steps are needed, those steps can be performed automatically or manually.

## Version Update

Once you start the tool an Update Prompt will appear asking to Update, press "Yes"

The tool, after the update, will be in a half updated stage and will present you a new Dialog.

<p align="center">
    <img src="images/Upgrade_Prompt_Choice205.png" alt="Image" style="width: 400px"/>
</p>

## Auto Update (Admin Rights Required)

![](images/capture2.png)

- **ADMINISTRATOR RIGHTS ARE REQUIRED FOR THIS METHOD**

![](images/capture2.png)

If you have Admin Rights you can Automatically Update Catalogue Browser.

When asked about the installed version select **EXTERNAL**

<p align="center">
    <img src="images/Upgrade_Prompt_External205.png" alt="Image" style="width: 200px"/>
</p>

The tool will download the Upgrade Assistant and prompt you to Open the Upgrade Assistant **As Administrator.**

<p align="center">
    <img src="images/Upgrade_Prompt_OpenAssistant.png" alt="Image" style="width: 400px"/>
</p>

<p align="center">
    <img src="images/Upgrade_Folder205.png" alt="Image" style="width: 400px"/>
</p>

Once Opened the Upgrade Assistant will look like this

<p align="center">
    <img src="images/Upgrade_Assistant_Home.png" alt="Image" style="width: 400px"/>
</p>

If you do not know where the Catalogue Browser tool installer is located press "Auto Detect", The Upgrade Assistant will try to find it for you.

The Upgrade Assistant will inform you if it finds the Installer or not.

If this prompt is shown then you have to Manually select the Catalogue Browser.exe file, you can refer to !["Find the Installer Location"](#Find-the-Catalogue Browser-installation-location) section to find it.

<p align="center">
    <img src="images/Upgrade_Assistant_NotFound.png" alt="Image" style="width: 400px"/>
</p>

**WARNING: SELECT THE Catalogue Browser.exe FILE AND NOT ANY OTHER FILE.**

**THE MANUAL SELECTION OVERRIDES ANY CONTROL AND WILL WORK AS IF THE SELECTED FILE IS Catalogue Browser.exe.**

**IF ANOTHER FILE IS SELECTED YOU COULD LOSE DATA.**

If the Auto Detect has found the installer or if you have selected a file using Manual Select the "Start Upgrade" button will become Enabled, press it to start the Upgrade.

Some Questions will be asked, those are listed down here.

- Do you want to preserve previous settings and data?
  - **[Suggested] Yes:** No data is lost during the Upgrade
  - No: The Upgrade Assistant will be performing a Clean Install resetting settings and data.
- Do you want to create a shortcut to Desktop?
  - **[Suggested] Yes:**  A new shortcut called "Catalogue Browser" will be created on the Desktop. 
  - No: No shortcut will be created. (To create the shortcut later refer to the "Create the shortcut" section)

 **(Note: The shortcut to the previous version won't work even if you choose no)**

After the Upgrade Assistant shows a Popup with "Done." you can close the app and start the "Catalogue Browser" shortcut on the Desktop.

<p align="center">
    <img src="images/Upgrade_Icon_Tool.png" alt="Image" style="width: 200px"/>
</p>

## Do not update
Selecting this option will momentarly downgrade the version to the previous one, this has been made to not disrupt the possibility to work if you cannot upgrade right away.

After the download Catalogue Browser will open, even if it shows version "2.0.5" it is running the 2.0.4, this happens because the app is not fully updated yet.

<p align="center">
    <img src="images/Prev_Version205.png" alt="Image" style="width: 600px"/>
</p>

## How to Install
Selecting this option will open this wiki page.



## Troubleshooting

### The auto-installation failed / Manual Update

Open the Catalogue Browser installer location, if you do not know where it is refer to ["Find the Installer Location"](#Find-the-Catalogue Browser-installation-location) section to find it.

It should look like this.

<p align="center">
    <img src="images/Upgrade_Folder_OldInstall.png" alt="Image" style="width: 300px"/>
</p>

Download the File at [this link](https://github.com/openefsa/tse-reporting-tool/releases/download/2.0.5/EFSA-Catalogue Browser-data-submission-tool-installer-win-64bit.zip) and extract everything into this folder.

The result should be this.

<p align="center">
    <img src="images/Upgrade_Folder_MidInstall.png" alt="Image" style="width: 200px"/>
</p>

Move any Folder and File that is not highlighted (app, config, jre, logs, temp, Catalogue Browser.exe) into the folder data, if windows asks to overwrite some files select Yes.

The expected result is this.

<p align="center">
    <img src="images/Upgrade_Folder_NewInstall.png" alt="Image" style="width: 200px"/>
</p>

Inside the data folder you should find the following

<p align="center">
    <img src="images/Upgrade_Folder_OldInstall.png" alt="Image" style="width: 300px"/>
</p>

The installation is now complete.

**(Note: the app folder might be missing if the previous installation had a modified githubConfig.xml)**

#### Create the shortcut

Right click on "preloader.exe", select "Show More Options" and then press "Create Shortcut"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut1.png" alt="Image" style="width: 300px"/>
</p>

Rename the Shortcut as "Catalogue Browser"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut2.png" alt="Image" style="width: 300px"/>
</p>

Right click on "Catalogue Browser" and press "Properties" then press "Change Icon"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut3.png" alt="Image" style="width: 400px"/>
</p>

Press "Browse"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut4.png" alt="Image" style="width: 400px"/>
</p>

Select the location of "Catalogue Browser.exe" inside the data folder in which you have just copyed the file and press "Open"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut5.png" alt="Image" style="width: 600px"/>
</p>

Select the Catalogue Browser icon and press "OK"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut6.png" alt="Image" style="width: 400px"/>
</p>

Press "Apply" and then "OK"

<p align="center">
    <img src="images/Upgrade_Folder_Shortcut7.png" alt="Image" style="width: 400px"/>
</p>

You now have the shortcut you can move everywhere you want that correctly opens the new version of Catalogue Browser.


### The Application closes itself and will not start - 1

Go to your user folder (Press "Windows" and "R" simultaneously, write %userprofile% and press "Enter")

Locate the folder with name ".javatools" and delete it

Restart Catalogue Browser from the shortcut.

### The Application closes itself and will not start - 2

Go to your user folder (Press "Windows" and "R" simultaneously, write %userprofile% and press "Enter")

Locate the folder with name ".javatools" open it, open the folder "installer" and launch "Upgrade Assistant.exe" as Administrator

Follow the previous instruction on how to use Update Assistant.

### The Application closes itself and will not start - 3

Go to your user folder (Press "Windows" and "R" simultaneously, write %userprofile% and press "Enter")

Locate the folder with name ".javatools" and delete it

Go to your Catalogue Browser installation folder and delete the contents

Download the file at [this link](https://github.com/openefsa/tse-reporting-tool/releases/download/2.0.5/EFSA-Catalogue Browser-data-submission-tool-installer-win-64bit.zip) and extract it into the folder.

The expected result is this.

<p align="center">
    <img src="images/Upgrade_Folder_NewInstall.png" alt="Image" style="width: 300px"/>
</p>

To create the Shortcut for the tool refer to "Create the shortcut" section.

### Find the Catalogue Browser installation location
If dont know the location of your Catalogue Browser installation folder Right Click the shortcut you use to launch the tool
(e.g. desktop icon) and:
  - Right-click and select `Properties`
  <p>
    <img src="images/Catalogue Browser Right-Click-Marked.png" alt="Catalogue Browser Right-Click"/>
  </p>
  
  - Under `Shortcut` tab,
  click the button
  `Open File Location`
  <p>
    <img src="images/Catalogue Browser Properties-Marked.png" alt="Catalogue Browser Properties"/>
  </p>
  
  - This will directly open the folder of your Catalogue Browser installation