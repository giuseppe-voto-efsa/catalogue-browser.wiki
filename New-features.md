![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Latest changes and improvements

***

### version 1.2.5
* New fixed minimum size for the search panel in the main page
* Added dynamic focus between the tree section and the search results, just move the mouse on the specific section and scroll
* Added forced focus on the search field so to don't loose it when moving the mouse through the various sections
* Added the auto-selection ability with a single click (or ctrl+a) for the text fields present under the term definition panel and the search field
* Added Interpreting and checking tool functions under the tools drop down item in the main menu:
  * Download and Install ICT: automatically download, install and setup the Interpreting and checking tool
  * Update ICT db: extract the MTX catalogue and manage it in a custom way for the ICT. The result is a lighter (because it cuts off useless data) and update excel file (because it use the catalogue used by the Catalogue browser) in compare with the previous version.
  * Launch ICT: launch the Interpreting and checking tool directly from the Catalogue browser without needed to open it from the specific installation path
* Added the ability to directly open the descriptive window for a specific term in the tree panel by simply double clicking on it
* Double click on the facet group for directly adding a facet (from the describe window)
* Modified some behaviors following the common standard (such as, "x" to close the window and "ok" to continue the operation)
* Ability to remove parent terms if adding facet terms which are child of them (when describing a term).
* Solved UI inconsistency:
  * New reorganized descriptive window
    * New composite for the buttons
    * Removed useless code and the close button
  * New background color
  * Used a standard window information for all the voices under the about main menu drop down list.
* New "View EFSA browser release notes" voice under the about main menu. It is useful to know everytime what is new with the latest version
* Auto update the version number of the release notes based on the configuration file
* Auto update the flag file on which is made the control for showing or not the release notes when a new update is performed
* New scrollable window for the release notes so to prevent to don't see parts of the notes when the list of changes is long (or in presence of small screens)
* Auto update the UI when the ICT process installation is done so the user don't need to restart the cat. browser
* Fixed the recreation of a parent term if adding a facet inside another group of facet (descriptive window)
* Fixed a bug which causes the program to crash if a user tries to close it before the catalogue was completely loaded
* Fixed a bug which was permitting to continue the export operation (from main menu) even if the close button was pressed
* Removed different bugs and warnings from the source code.

***

### version 1.2.4
* New release notes window when an update occurs
* Ability to surf the main page even if other pages are opened (useful especially from the descriptive window).
_Note that in some particular windows the user is not able to surf the main one._
* New back and forward buttons (**removed**)
* New goto voice from the term information panel (**removed**)


<p align="right">
   <a href="FAQ">Next</a>
</p>
<p align="right">
   <a href="CheckCatalogueUpdates">Previous</a>
</p>