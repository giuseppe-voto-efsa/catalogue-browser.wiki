![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Installation process for internal EFSA's users
1. Create a local folder to store the EFSA catalogues browser. For example you can create a _**D:\PortableApps\EFSA**_ folder.

![](images/install5.png)

2. Download the installer by selecting the appropriate version for your operating system. Check whether your computer is running a 32-bit OS or 64-bit by following the [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64):
   * [Catalogue browser 64bit](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-64bit.zip)
   * [Catalogue browser 32bit](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-32bit.zip)

3. The download should automatically start. Once the download is completed, extract all the content of the zip file into the previous created _**C:\EFSA**_ folder (using any tool able to handle .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR). The file extraction will create a sub-folder named _**EFSA-catalogues-browser-installer-win-64**_ (or _**EFSA-catalogues-browser-installer-win-32**_ depending the downloaded version).

**_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

4. Enter inside the extracted folder which shall contains:

   * 2 folders named _**config**_ and _**jre1.8.0.111**_ (_**jre1.8.0.152**_ if you installed the 32-bit version)
   * 1 executable file _**launcher**_ (or _**launcher.exe**_).

![](images/install6.png)

5. Double click on the 'launcher.exe' file to start the installation. This will automatically check on GitHub the latest available release of the EFSA catalogues browser and will download it into your local machine, hence make sure to have an available internet connection before launching the application. Once complete, the program will automatically open (allow up to 5 minutes for this depending on the operating system). The main page will look as following:

![](images/install3.PNG)

_**If a connection error occurs even when you are connected to internet**_ (as an example you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher), please modify the proxy configuration, as described [here](ProxyConfiguration).

_Note that the application shall always be launched from the _**launcher.exe**_ file in order to allow the system to check for updates._

## Downloading the installer
1. Create a local folder to store the EFSA catalogues browser. For example you can create a _**C:\EFSA**_ folder.
2. Download the installer by selecting the appropriate version for your operating system (if your system is running Windows 10 use the 64-bit version, if not, to check whether your computer is running a 32-bit OS or 64-bit, please read this [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64) - the tool is currently available only for Windows platforms):
* [64-bit version](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-64bit.zip)
* [32-bit version](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-32bit.zip)

3. The download should automatically start. Save the zip file in the target folder.

The installer will allow you to check, at every run, if a new release of the tool is available and, in case, you will be prompted for automatic updates.


**_Notes for EFSA internal users only:_** To avoid issues with the antivirus, create a folder _D:\PortableApps_ and install the tool in there.


## Extracting the installer
Unzip the downloaded file (you can use any tool handling .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR) and extract the files in the target folder.

The file extraction will create a sub-folder named _**EFSA-catalogues-browser-installer-win-64**_ (or _**EFSA-catalogues-browser-installer-win-32**_ depending the downloaded version).

**_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

The folder shall contain:

* 2 folders named _**config**_ and _**jre1.8.0.111**_ (_**jre1.8.0.152**_ if you installed the 32-bit version)
* 1 executable file _**launcher**_ (or _**launcher.exe**_).

## Launching the application
Double click the _**launcher**_ file to start the installation. This will automatically check on GitHub the latest available release of the EFSA catalogues browser and will download it into your local machine, hence make sure to have an available internet connection before launching the application.

_**If a connection error occurs even when you are connected to internet**_ (as an example you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher), please modify the proxy configuration, as described [here](ProxyConfiguration).

You will see a progress bar showing the installation progress. At the end of the process the tool will be automatically started.

Note that the application shall always be launched from the _**launcher**_ file in order to allow the system to check for updates.