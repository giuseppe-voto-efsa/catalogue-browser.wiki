![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)
# Main menu

The main menu consists of a composite list of drop-down buttons that allow you to interact with the most important components of the system. These buttons are accessible from the majority of windows, excluding windows that display errors and require input from the user.

![](images/main_menu.png)

Summary of the contents:

* [File](#file)
  * [New local catalogue](#new-local-catalogue)
  * [Open catalogue](#open-catalogue)
  * [Open DC config](#open-dc-config)
  * [Import catalogue](#import-catalogue)
  * [Download catalogue](#download-catalogue)
  * [Download DC](#download-dc)
  * [Close catalogue](#close-catalogue)
  * [Delete catalogue](#delete-catalogue)
  * [Exit](#exit)

* [View](#view)
  * [Expand node](#expand-node)
  * [Collapse node](#collapse-node)
  * [Collapse tree](#collapse-tree)

* [Tools](#tools)
  * [Import excel](#import-excel)
  * [Export excel](#export-excel)
  * [Import pick-list](#import-pick-list)
  * [Favourite pick-list](#favourite-pick-list)
  * [Delete pick-list](#delete-pick-list)
  * [Search preferences](#search-preferences)
  * [Catalogue preferences](#catalogue-preferences)

* [Additional tools for MTX catalogue](#additional-tools-for-mtx-catalogue)
  * [Download and Install ICT](#download-and-install-ict)
  * [Update ICT db](#update-ict-db)
  * [Launch ICT](#launch-ict)

* [About](#about)
  * [Apache derby notice](#apache-derby-notice)
  * [About EFSA catalogues browser licence](#about-efsa-catalogues-browser-licence)
  * [View catalogue release notes](#view-catalogue-release-notes)
  * [View Catalogue browser release notes](#view-catalogue-browser-release-notes)

* [DCF log in](#dcf-login)

## File
The ‘File’ menu item is a graphical control element, which contains all the commands relating to the handling of catalogues.
![](images/file.png)

### New local catalogue
The EFSA Catalogue browser allows you to create your own catalogue for personal uses. These catalogues are named _local catalogues_, and they can be created by clicking in the main menu **File → New local catalogue**. The following window will be opened asking to type the catalogue name needed for the new local catalogue.

![](images/catalogues-new-local.png)
 
Note that it is necessary to type at least three characters to create a valid catalogue name. It is also suggested to avoid spaces for simplicity (spaces will be replaced by underscores if they are inserted). Once the catalogue name is chosen, press the Ok button to create it. 
The new local catalogue will subsequently be available in the list of openable catalogues. Before a specific catalogue has been downloaded, the local catalogue will contain the master hierarchy without any extended terms. 

#### Important note
Every catalogue must have a master hierarchy, which is, a hierarchy containing all the terms of the catalogue that are used by the other hierarchies. A hierarchy is considered as the master one if its code is equal to the catalogue code. For example, consider a catalogue with code MTX_TEST. In this case, the hierarchy with code MTX_TEST will be considered as the master hierarchy. Note that if the master hierarchy is not present, an error will be shown.

### Open catalogue
Opening a catalogue related to loading data into the tool user interface, in order to browse it using the tool functions. You can open a catalogue by clicking **File → Open catalogue**. 

![](images/catalogues-open.png)

From the appearing list of catalogues, select the catalogue you want to open and press the ‘Open’ button. Both official and local catalogues are present at this stage. Local catalogues are marked by a ‘Not applicable’ version and a ‘Local catalogue’ status.
Once a catalogue is opened, its data will load and the catalogue label will reflect the catalogue code and version.

_Note that a catalogue can be opened only if it was previously downloaded/imported._

### Open DC config
The tool allows the visualisation of a previously downloaded Data Collection Configuration (DCC). This means that all the tables and variables involved in each downloaded data collection can be checked.
A DCC can be opened by clicking in the main menu **File → Open DC config**. A new window opens, listing all the downloaded data collections.

![](images/dcc-open.png)

In this window it is possible to directly open the catalogue and the hierarchy related to the variables of the data collection, by selecting a variable and clicking the ‘Open’ button.

![](images/dcc-open-catalogue.png)

### Import catalogue
This command allows you to import an EFSA catalogue into the software when you do not have a DCF account. 
In particular, you must have an .ecf file on your computer. This is a customised file released exclusively by EFSA and contains a catalogue in a special format, which can be imported into the tool by clicking from the main menu File → Import Catalogue . 
A browsing window opens allowing you to select the .ecf file you want to import. A notification will be displayed when the process is successfully completed. 
Currently, the **MTX(FoodEx2 Matrix)** and the **PARAM **catalogues are available in .ecf form and can be downloaded from the [Login w/o DCF Account](https://github.com/openefsa/catalogue-browser/wiki/Use-the-tool-without-DCF-account) section.

_Note that before importing a new catalogue it necessary to close the current catalogue._

### Download catalogue
You can see which catalogues are available in DCF by clicking on the main menu **File → Download catalogue**. The following window opens showing the catalogues with their scope note and version number:

![](images/catalogues-download.png)

Select which catalogues should be downloaded by checking the boxes located on the left of the catalogues names. Then, press the ‘Download’ button to start the catalogues downloading process (the download progresses are tracked by progress bars) .

_Note that catalogues can be downloaded only if you are successfully logged in to the DCF._

### Download DC
A data collection configuration (DCC) is a list of tables (fact tables) which contains the variables that a data provider user should report to EFSA. In particular, each variable can be related to a specific EFSA catalogue.

The EFSA catalogue browser allows downloading the configurations of the data collections the user is interested in, in order to directly visualise them into the tool. Moreover, the tool automatically detects all the catalogues involved in the chosen data collection, and downloads them into the user's computer.

A data collection configuration can be downloaded by clicking in the main menu **File → Download DC**. The example bellow display all the data collections which are available for the specific DCF account:

![](images/dcc-download.png)

It is possible to download the selected data collection by pressing the 'Download' button. As described above, the tool will also download the catalogues involved in the selected data collection. To keep the user updated on the download progress, a window with the download progress will appear.

![](images/dcc-progress.png)

_Note that if the download process is not finished, then no action can be performed in the Tool._

### Close catalogue
Closing a catalogue means to unload all its data from the tool user interface. A catalogue can be closed simply by clicking **File → Close catalogue**.

### Delete catalogue
A catalogue can be deleted by clicking in the main menu **File → Delete catalogue**. A window listing all download catalogues will appear, in order to select a subset of catalogues you want to delete .

![](images/catalogues-delete.png)

_Note that it is allowed to delete catalogues only if no catalogue is opened. If a catalogue is opened, then it is necessary to close it before making deletions._

### Exit
In order to exit the application, click in the main menu **File → Exit**.


## View
The ‘View’ item contains all the commands relating to how the items inside the tree should be displayed.

![](images/view.png)

### Expand node
Expand a tree node i.e. all terms under a selected term in the tree will be opened.

### Collapse node
Collapse a tree node i.e. all terms under a selected term in the tree will be closed.

### Collapse tree
Collapse the navigation shaft i.e. all open elements of the main shaft will be closed.


## Tools
The ‘Tools’ item handles all the commands regarding import/export excel file and other user customisations.

![](images/tools.png)

### Import Excel
It is possible to import a catalogue into the tool also through an .xlsx file. The use of this method is not supervised by EFSA; therefore, it should be used only by expert users. In particular, this import method works only with local catalogues. To import an ‘.xlsx’ file, open a local catalogue and click in the main menu **Tools → Import excel**. An explorer window will appear, in order to select the ‘.xlsx’ file to import. A notification will be shown as the import process finishes.

### Export Excel
Sometimes it is easier to perform general operations using an Excel worksheet, since it has some built-in functions. The EFSA Catalogue browser provides a way to export an ‘.xlsx’ version of a catalogue, if there is need to explore it using Excel. More precisely, open the catalogue to export and click in the main menu **Tools → Export excel**. An explorer window will appear, in order to select where to save the ‘.xlsx’ file. A notification will appear as soon as the export process finishes.

_Please, note that it is possible to use the export ‘.xlsx’ and import ‘.xlsx’ together to easily modify the contents of a local catalogue._

### Import pick-list
Once a pick-list is created (e.g. by saving as .CSV a spreadsheet with the appropriate structure and content), it is sufficient to click in the main menu **Tools → Import pick-list**. An explorer window will be opened, in order to select the .csv file to import.

### Favourite pick-list
In order to use a pick-list, it is necessary to define first, which is the ‘favourite’ one. This can be done by selecting in the main menu **Tools → Favourite pick-list**. This way the software will use the selected pick-list. The pick-list terms can be visualised by simply right clicking anywhere in the tree main panel and selecting the menu item ‘Favourite picklist’. This will open a new window very similar to the one used for the recently described terms. The search bar works exactly in the same way as the one used in the recent terms window (i.e. it uses the term names to filter the results). Here, either the term codes can be copied or the term can be loaded into the describe window in order to modify their predefined facets. This functionality helps saving time and avoiding encoding errors, since it’s using standardised codes.

### Delete pick-list
If an imported pick-list is not needed any more, it is possible to delete it by clicking in the main menu **Tools → Delete pick-list**.

### Search preferences
The Catalogue browser allows a customisation of search results. More precisely, it is possible to filter which type of terms should be included in the results and which implicit attributes of the terms have to be taken into consideration while searching keywords inside the terms. Please, note that the catalogue should have either the type of term attribute or at least one implicit attribute defined in its structure, in order to be able to use the search preferences. The search preferences can be accessed by clicking in the main menu **Tools → Search preferences**.

### Catalogue preferences
These preferences are general preferences related to the current catalogue. These preferences can be accessed by clicking in the main menu **Tools → Catalogue preferences**. The following preferences can be customized:
* **Min search chars:** this value is the minimum number of characters that has to be inserted in a search panel in order to execute the search. The default value is set to 3, since searching terms using only two letters could return too many, not related, results
* **Logging:** this value can be either set to TRUE or to FALSE. A TRUE value means that a log file will be created while the Catalogue browser is working with the current catalogue. This is needed only for de-bugging purposes and should be avoided during normal operations, since a new file is created each time the browser is opened. A FALSE value means that a log file will not be generated by the system
* **Copy implicit facets:** this value can be either set to TRUE or to FALSE. A TRUE value means that implicit facets codes will be shown in the full codes in the Describe window. Unless there are specific needs, the value should be set at FALSE, since while reporting data the implicit facets shall not be reported. This preference is ignored if the catalogue does not support implicit facets
* **Max recent terms:** the maximum number of recently described terms recorded by the tool. This preference is ignored if the catalogue does not support implicit facets
* **Enable business rules:** This value can be either set to TRUE or to FALSE. A FALSE value means that the business rules checks will be disabled in the Describe window. Domains which are related to consumption should set this value to TRUE, since these rules were created specifically for consumption data.

## Additional tools for MTX catalogue
The ‘Tools’ item provide additional functions when the [MTX (FoodEx2 Matrix)](https://github.com/openefsa/catalogue-browser/wiki/CheckCatalogueUpdates) catalogue is open in the browser.
Check the [Interpreting and Checking Tool Guide](https://github.com/openefsa/Interpreting-and-Checking-Tool/wiki) for more information.

![](images/tools_foodex1.png)

### Download and Install ICT
This item, visible only when the ICT is not installed and the MTX catalogue is the currently opened catalogue in the Catalogue browser, allows the user to download and install the Interpreting and checking tool (ICT) inside the Catalogue browser. Please, be sure that you are properly connected to internet before installing the tool. After the download process, an extraction of the zip file will be performed followed by a setting up process, which will move all the needed files in each proper folder **automatically**! 

_Please, note that once the tool has been correctly installed the download and install item will be replaced with two more items under the tools drop-down list in the main menu (Update ICT db and Launch ICT)._

![](images/tools_foodex2.png)

### Update ICT db
This item,, visible only and only if the ICT is correctly installed and the MTX catalogue is the currently opened catalogue in the Catalogue browser, allows the user to update the ICT’s database. This new feature (introduced in version 1.2.5 of the Catalogue browser) allows exporting the current opened version of the MTX catalogue in a customised mode. This will be exported as an '.xlsx' format file in which will reside all the information used by tool. Please, note that the '.xlsx' file will be stored in the following path: _'../app/Interpreting_Tool/Foodex2.xlsx’_

### Launch ICT
This item, visible only and only if the ICT is correctly installed and the MTX catalogue is the currently opened catalogue in the Catalogue browser, allows the user to launch the ICT directly from the Catalogue browser. Please, note that if the tool is open and the launch button is pressed then the excel file will be just refreshed since just one instance of the tool can exists per time. Before launching the tool, please, be sure that you have the latest database version or, in case you want to update it then close the tool, update the database and then restart the ICT.

## About
From this item you can access the commands that allow you to view all the information regarding the latest software and catalogues updates as well as license of usage.

![](images/about.png)

### Apache derby notice
Open the Apache Derby licence. Apache derby is the SQL database used within the application.

### About EFSA catalogues browser licence
The EFSA catalogue browser is subjected to a software licence, which can be also visualised in the Tool interface. The licence can be visualized simply by clicking in the main menu **About → About EFSA Catalogues Browser licence**.

### View catalogue release notes
Each catalogue version comes with new changes in the catalogue contents. The Catalogue browser allows viewing the changes, which were made between the second-last and the last catalogue version. In particular, it is sufficient to open the catalogue of interest and then to click in the main menu **About → View catalogue release notes**. A window will appear showing all the operations which were made on the catalogue. Moreover, a description and a note which summarise the changes are also displayed.

### View Catalogue browser release notes
In this window, accessible from **About → View EFSA browser release notes**, it is possible to check every time all the information regarding the current installed version of the Catalogue browser (i.e. new added features and resolved bugs).

## DCF Login
See [DCF login](DCFLogin).


<p align="right">
   <a href="SearchPanel">Next</a>
</p>
<p align="right">
   <a href="MainPanel">Previous</a>
</p>