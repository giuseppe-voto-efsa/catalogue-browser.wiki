![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## For EFSA Users Using Windows 10
Please note that if you are an internal EFSA user who has received the Windows 10 update then the following steps should be followed in order to correctly install the Catalogue browser:

1. Click on the "Start" button (bottom left corner of the screen), search for "Software Center" and open it, as shown below:

   ![Start](images/start.PNG)

2. Now that the Software Centre is open, search for the "Catalog browser" and select it

   ![Software Center](images/software%20center.PNG)

3. Click on the "Install" button located at the bottom right corner of the Software Centre screen

   ![Install](images/install.PNG)

_Please note that the Software Center will automatically create a shortcut of the Catalogue brower in the Desktop once the installation is complete._

In addition, note that the root folder that contains the files used by the tool are located in the following folder: **C:\Users\your_username\AppData\Local\EFSA_Catalogue_browser_x64**. 

If the AppData folder is not visible then follow the instructions described in this [link](https://support.microsoft.com/en-za/help/4028316/windows-view-hidden-files-and-folders-in-windows-10).

## For EFSA Users Using Windows 7 (or lower)
1. Create a local folder to store the EFSA catalogues browser into the _D:\PortableApps_ folder so to avoid issues with the antivirus. For example you can create a _**D:\PortableApps\EFSA**_ folder.

   ![](images/install5.png)

2. Download the installer by selecting the appropriate version for your operating system. Check whether your computer is running a 32-bit OS or 64-bit by following the [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64):
   * [Catalogue browser 64bit](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-64bit.zip)
   * [Catalogue browser 32bit](https://github.com/openefsa/catalogue-browser/releases/download/1.2.5/EFSA-catalogues-browser-installer-win-32bit.zip)

3. The download should automatically start. Once the download is completed, extract all the content of the zip file into the previous created _**D:\PortableApps\EFSA**_ folder (using any tool able to handle .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR). The file extraction will create a sub-folder named _**EFSA-catalogues-browser-installer-win-64**_ (or _**EFSA-catalogues-browser-installer-win-32**_ depending the downloaded version).

   **_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

4. Enter inside the extracted folder which shall contains:

   * 2 folders named _**config**_ and _**jre1.8.0.111**_ (_**jre1.8.0.152**_ if you installed the 32-bit version)
   * 1 executable file _**launcher**_ (or _**launcher.exe**_).

   ![](images/install6.png)

5. Double click on the 'launcher.exe' file to start the installation. This will automatically check on GitHub the latest available release of the EFSA catalogues browser and will download it into your local machine, hence make sure to have an available internet connection before launching the application. Once complete, the program will automatically open (allow up to 5 minutes for this depending on the operating system). The main page will look as following:

   ![](images/install3.PNG)

   If you can see the main page correctly without having received any error, then continue the guide with the [first software configuration](https://github.com/openefsa/catalogue-browser/wiki/First-Configuration).

_**If a connection error occurs even when you are connected to internet**_ (as an example you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher), please modify the proxy configuration, as described [here](ProxyConfiguration).

_Note that the application shall always be launched from the _**launcher.exe**_ file in order to allow the system to check for updates._


<p align="right">
   <a href="First-Configuration">Next</a>
</p>
<p align="right">
   <a href="Installation">Previous</a>
</p>