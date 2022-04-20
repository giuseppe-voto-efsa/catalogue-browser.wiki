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
the tool installed and used,
can simply follow
the instructions in the [wiki](External-Users).

**Users that have already installed
any version of the tool**
could follow the installation process below
to avoid losing the information
already locally stored in the tool.

### Tool update

1. Find the folder where the Catalogue Browser tool is currently installed (see [instructions](#find-your-Catalogue-Browser-installation-folder) below if you don’t know how) and in this folder
    * Delete the `CatalogueBrowser.exe` file
    * Delete the `jre1.8.0_221` or `jre1.8.0_221_x86` folder
2. Download the latest zip file, depending on whether you are using the 32-bit or 64-bit version (see [instructions](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64) if you are unsure
    * **[32-bit](/openefsa/external-installer/releases/latest/download/EFSA-catalogues-browser-installer-win-32bit.zip)**
    * **[64-bit](/openefsa/external-installer/releases/latest/download/EFSA-catalogues-browser-installer-win-64bit.zip)**
3. Extract the contents of the zip file where the Catalogue Browser tool is currently installed
    * Copy and paste the `CatalogueBrowser.exe` file from the folder you unzipped
4. Download the appropriate Java SE Runtime Environment 8u221 (JRE)
   based on your operating system (32-bit or 64bit)
     * Open the [**Oracle create account**](https://profile.oracle.com/myprofile/account/create-account.jspx) webpage,
   to create an Oracle account and log in.
   ![Create your Oracle Account](images/create-your-oracle-account.png)
     * Next, navigate to the
   [Java SE 8 Archive Downloads (JDK 8u211 and later)](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html)
     * Search inside the page for the
   `Java SE Runtime Environment 8u221`
   ![Oracle JRE 8u221 download](images/oracle-jre-8u221-download_Marked.png)
     * Once you find it, download the appropriate version
        * **32-bit** `jre-8u221-windows-i586.tar.gz`
        * **64-bit** `jre-8u221-windows-x64.tar.gz`

     * Accept the license agreement
   ![Oracle JRE 8u221 download - Licenese Agreement](images/oracle-jre-8u221-download-license-lightbox_Marked.png)
     * If the webpage prompts you to enter your credentials, do so.
   The download should start, afterwards, automatically.
     * Copy the file
   from the folder where you downloaded it,
   into your EFSA Catalogue Browser folder.
   ![JRE compressed file in CB folder](images/efsa-catalogue-browser-installer-win-64bit-jre-tar-gz_Marked.png)
     * Using a file extraction program (WinRAR, 7zip, etc.),
     * Extract the contents of the file you downloaded
        * `jre-8u221-windows-i586.tar.gz` or
        * `jre-8u221-windows-x64.tar.gz`
     ![Extract tar.gz to folder](images/efsa-catalogue-browser-installer-win-64bit-jre-tar-gz-extract-here.png)
     * The extraction process will create a `.tar` file, then use the extraction program again on the `.tar` file
     and extract its contents
     ![Extract tar to folder](images/efsa-catalogue-browser-installer-win-64bit-jre-tar-extract-here.png)
     * This will generate a folder named `jre1.8.0_221`
       ![JRE 64-bit folder](images/efsa-catalogue-browser-installer-win-64bit-jre.png)
     * If you downloaded the 32-bit version,
       rename the folder to `jre1.8.0_221_x86`
       ![JRE 32-bit folder](images/efsa-catalogue-browser-installer-win-32bit-jre.png)
5. Extract the contents of the zip file
6. Launch the `CatalogueBrowser.exe` to get the latest version of the Catalogue Browser tool.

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
