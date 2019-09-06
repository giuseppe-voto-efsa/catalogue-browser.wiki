![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Installation process for external EFSA's users
1. Create a local folder in which to store the EFSA catalogues browser (e.g. _**C:\EFSA**_).

   ![](images/install1.PNG)

2. Download from the [Requirements](https://github.com/openefsa/catalogue-browser/wiki/Requirements) section the installer by selecting the appropriate version for your operating system. Check [here](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64) if your computer is running a 32-bit  or 64-bit OS.

3. Once the download is completed, extract the content of the zip file into the folder created previously (_**C:\EFSA**_) Please it is recomanded to extract the zip file using tool able to handle this kind of file, such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR. The file extraction will create a sub-folder named _**EFSA-catalogues-browser-installer-win-64**_ (or _**EFSA-catalogues-browser-installer-win-32**_ if downloaded the 32bit version).

   **_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

4. The extracted folder shall contains the following:

   * the _**config**_ folder,
   * the _**jre_version_number**_ (_**jre_version_number_x86**_ if you installed the 32-bit version) folder,
   * the file named _**CatalogueBrowser.exe**_.

   ![](images/install2.PNG)

5. Double click on the 'CatalogueBrowser.exe' file to start the installation. This will automatically check if there is a new version of the tool available on GitHub; hence make sure to have an available internet connection before launching the application. Once complete, the program will automatically open (allow up to 5 minutes for this depending on the operating system) the main page will look as following: 

   ![](images/install3.PNG)

   If you can see the main page correctly without having received any error, then continue the guide with the [first software configuration](https://github.com/openefsa/catalogue-browser/wiki/First-Configuration).

6. If the following error message appears after launching the application then most probably you do not have
admin rights on your computer. You can either try to install the software in another drive (if available) or refer to the Information Technology (IT) colleagues of your organisation.

   ![](images/install4.png)

_**If the connection problem persists even if you are connected to the Internet then you will need to change the proxy parameters as explained [here](ProxyConfiguration).

_Note that the application shall always be launched from the _**.exe**_ file in order to allow the system to check for updates._


<p align="right">
   <a href="First-Configuration">Next</a>
</p>
<p align="right">
   <a href="Installation">Previous</a>
</p>