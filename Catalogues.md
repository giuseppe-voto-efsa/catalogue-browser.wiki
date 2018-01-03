![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)
# Managing catalogues

## Downloading EFSA catalogues

You can see which are the available catalogues in DCF by clicking in the main menu _**File → Download catalogue**_. This will open the following window, showing the catalogues with their scope note and version number:

![](images/catalogues-download.png)

Select which catalogues should be downloaded by checking the boxes located on the left of the catalogues names. Then, press the “_**Download**_” button to start the catalogues downloading process (the download progresses 
are tracked by progress bars).

Note that catalogues can be downloaded only if you are successfully logged in to the DCF. 

## Importing a catalogue from .ecf

This method allows importing into the tool an EFSA catalogue without having DCF credentials. _**Note that this function should be used only by users who do not have a DCF account!**_

In particular, you must have an .ecf file in your machine, which is a particular file released by EFSA. This file is actually a catalogue in a special format, which can be imported into the tool by clicking in the main menu _**File → Import catalogue**_. This opens an explorer window, which allows you to select the .ecf file you want to import. At the end of the process a notification will be shown.

Note that before importing a new catalogue it necessary to close the current catalogue.

## Opening a catalogue

Opening a catalogue means to load its data into the tool user interface, in order to make it browseable using the tool functions. You can open a catalogue by clicking _**File → Open catalogue**_. This will open the following window:

![](images/catalogues-open.png)

Select which catalogue you want to open and press the "_**Open**_" button to confirm the choice. Here are present both official and local catalogues. Local catalogues are marked by a “_**Not applicable**_” version and a “_**Local catalogue**_” status.

Once a catalogue is opened, its data will be loaded and the catalogue label will change showing the catalogue code and version, as shown in the following figure:

![](images/catalogues-label.png)

Note that a catalogue can be opened only if it was previously downloaded/imported.

## Deleting a catalogue

A catalogue can be deleted by clicking in the main menu _**File → Delete catalogue**_. The following window will appear, in order to select a subset of catalogues you want to delete.

![](images/catalogues-delete.png)

Note that it is allowed to delete catalogues only if no catalogue is opened. If a catalogue is opened, then it is necessary to close it before making deletions.

## Closing a catalogue

Closing a catalogue means to unload all its data from the tool user interface. A catalogue can be closed simply by clicking _**File → Close catalogue**_.

## Local catalogues

The EFSA catalogue browser allows you to create your own catalogue for personal uses. These catalogues are named _**local catalogues**_, and they can be created by clicking in the main menu _**File → New local catalogue**_. The following window will be opened asking to type the catalogue name needed for the new local catalogue:

![](images/catalogues-new-local.png)

Note that it is necessary to type at least three characters to create a valid catalogue name. It is also suggested to avoid spaces for simplicity (spaces will be replaced by underscores if they are inserted).

Once the catalogue name is chosen, press the Ok button to create it. Now the new local catalogue will be available in the list of openable catalogues.

At the beginning, a local catalogue is empty, that is, it has not any term and it has just the master hierarchy named with the local catalogue name which was typed before.

### Enabling FoodEx2 features for local catalogues
The FoodEx2 catalogue is a very peculiar catalogue, since it has a complicated structure. In order to easily manage this complexity, several ad hoc features for this specific catalogue were developed, such as the check of the FoodEx2 encodings correctness in the describe window (i.e. the business rules). In particular, the tool enables these features related to the FoodEx2 if the code of the code of a local catalogue is _**MTX**_ or if it is ***MTX_*** plus whatever word (e.g. _**MTX_FIRSTCOPY**_).

### Importing data from Excel file
It is possible to import a catalogue into the tool also through an .xlsx file. The use of this method is not supervised by EFSA; therefore it should be used only by expert users. In particular, this import method works only with local catalogues. To import an .xlsx file, open a local catalogue and click in the main menu _**Tools → Import excel**_. An explorer window will appear, in order to select the .xlsx file to import. A notification will be shown as the import process finishes.

## Exporting a catalogue into an Excel file
Sometimes it is easier to perform general operations using an Excel worksheet, since it has some built-in functions. The EFSA catalogue browser provides a way to export an .xlsx version of a catalogue, if there is need to explore it using Excel. More precisely, open the catalogue to export and click in the main menu _**Tools → Export excel**_. An explorer window will appear, in order to select where to save the .xlsx file. A notification will appear as soon as the export process finishes.

Note that it is possible to use the export .xlsx and import .xlsx together to easily modify the contents of a _**local catalogue**_.