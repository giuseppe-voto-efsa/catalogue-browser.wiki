![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Manual Actions
EFSA has released a new installer for the Catalogue Browser
due to [security issues](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-44832)
associated with the log4j library of Java.
The security risks are considered unlikely
for the type of application like the Catalogue Browser tool,
but we invite you to update the tool to the new version
that uses a secure version of log4j,
at your earliest convenience.

**New users** that do not already have
the v1.2.9 of the tool already
installed and used,
can simply follow
the instructions in the [wiki](External-Users.md).

**Users that have already installed
the v1.2.9 but have not used the tool**
could delete the currently installed tool
and follow again the installation instructions
from the [wiki](External-Users.md).

**Users that have already installed
and used the v1.2.9 and have used the tool**
could follow the installation process below
to avoid losing the information
already locally stored in the tool.

### Tool update for current users of v1.2.9
  - Download the latest zip file, depending on whether you are using the 32-bit or 64-bit version (see [instructions](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64) if you are unsure):
    - **[32-bit](/openefsa/catalogue-browser/releases/latest/download/EFSA-catalogues-browser-onlyapp-win-32bit.zip)**
    - **[64-bit](/openefsa/catalogue-browser/releases/latest/download/EFSA-catalogues-browser-onlyapp-win-64bit.zip)**
  - Extract the contents of the zip file
  - Find the folder where the Catalogue Browser tool is currently installed (see [instructions](#find-your-Catalogue-Browser-installation-folder) below if you don’t know how) and in this folder:
    - Delete the `CatalogueBrowser.exe` file
    - Copy and paste the `CatalogueBrowser.exe` file from the folder you unzipped
  - Launch the `CatalogueBrowser.exe` to get the latest version of the Catalogue Browser tool.

### Find your Catalogue Browser installation folder
If you are unsure about
the exact location of your Catalogue Browser installation folder,
go to the shortcut you use to launch the tool
(e.g. desktop icon) and:
  - Right-click and select `Properties`
  <p>
    <img src="images/CB Right-Click-Marked.png" alt="Catalogue Browser Right-Click"/>
  </p>
  - Under `Shortcut` tab,
  click the button
  `Open File Location`
  <p>
    <img src="images/CB Properties-Marked.png" alt="Catalogue Browser Properties"/>
  </p>
  - This will directly open the folder of your Catalogue Browser installation
  ![Catalogue Browser Folder 64-bit](images/CB_Folder_64-bit.png)

### Find the correct Catalogue Browser version (32-bit or 64-bit)
If you are unsure if you have installed
the 32-bit or 64-bit version,
you can check it by accessing the folder
where the Catalogue Browser tool is installed (instructions above)
and locate the folder
that starts with the letters “jre”.
  - If the folder's name ends in “x86”, you are using the **32-bit** version
  ![Catalogue Browser Folder 32-bit](images/CB_Folder_32-bit_Marked.png)
  - Otherwise, you are using the **64-bit** version
  ![Catalogue Browser Folder 64-bit](images/CB_Folder_64-bit_Marked.png)

Once you have retrieved
the information regarding
the version of your Catalogue Browser tool,
please proceed with downloading the respective version,
by following the instructions provided
in the section [Tool update for current users of v1.2.9](#tool-update-for-current-users-of-v129).
