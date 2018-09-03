![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The describe feature is the most important function of the program as it allows you to create complex codes using facets. Therefore, this functionality is only enabled for catalogues that have facets available (such as the MTX (FoodEx2 Matrix) catalogue). In the following subsections some of the most important components of this feature will be presented together with a series of examples.

## Description starting from the base term
To be able to describe a term, go to the main page and referring to the tree structure, select the term you want to add facets to. In order to open the describe window, double-click directly on the term or right-click on it and then select the Describe item. Once the describe window is open the first thing that will be automatically done by the software is to load the term you have just selected and treat it as a base term of the whole code. 
On the left of the window all the facets for the described term are listed grouped by their type (the implicit facets were automatically added by the Tool), while on the upper right the codes related to the described term are shown. In particular, the full code of the term is displayed, which is generated starting by the base term code, concatenated with the explicit facets codes with the following syntax:

**_BaseTermCode#FacetHeader1.FacetCode1$FacetHeader2.FacetCode2$..._**

![](images/describe.png)

In the above figure, Andigena was chosen as base term and the Slicing process facet was added. Moreover, the software provides also an interpreted version of the full encoding. Please, note that if ‘copy implicit facets’ preference is set to TRUE (in the ‘user preferences’ entry of the menu ‘Tools’), the full code and the interpreted code would include the implicit facets codes as well. 

### Business rules for FoodEx2 catalogue
The Tool communicates with the user through two graphical elements of the describe window. In particular, the window includes a “semaphore”, which is a canvas highlighting through its colour the eventual presence of potential errors and their severity (Overall warning level). Moreover, a log console (Message Log) sends messages explaining the possible issues encountered during the encoding until now. Note that also the messages are coloured based on the severity colour scale, but are not necessarily linked to the semaphore colour. In fact, some messages can be somewhat serious, but if the Tool cannot conclude that there is a real mistake, the semaphore will not be changed. These peculiar messages usually suggest checking some facets, because they may be one of the allowed exceptions or a serious error. Green messages and semaphores say that no known potential mistake was identified. Yellow and red colours instead, warn that a low level and a high level warning were raised respectively. In both cases, the user should check accurately the possible errors following the messages of the log console.

### Adding new facets
New facet descriptors can be added to the base term simply right clicking on a facet group, and then clicking the “Add” menu item in the contextual menu.

![](images/describe-add.png)

Once the Add menu item is clicked a window will be opened, displaying all the facet descriptors related to the chosen facet category. In this window the user can select which descriptors for the chosen facet to add to the base term. If the selected facet group allows adding more than one element, then the multiple selection will be enabled, that is, the checkboxes located on the left of the terms names will appear. These checkboxes can be used to select multiple descriptors at a time for the facet (if allowed).

![](images/describe-select-facets.png)

The interface of this window is very similar to the main page of the Tool; therefore its usage is intuitive. In fact, a tree which allows browsing the facet descriptors and a search box to search through them are provided (the global search options are used here as well as in the main page search). Moreover, all the relevant data related to the descriptors are reported (i.e. scope notes with links and implicit attributes).
Note that an additional box called Selected Elements is present. This box is used only in the multiple selection case and it contains all the facets which were selected until that moment and allows reading their information and possibly to remove them from the selection. In fact, the facet descriptors will be actually added only if the Ok button is clicked.

The search panel works exactly in the same way as the main one. The only difference lies on how the results are shown. In fact, a simple search results window is opened when the Go button or the ENTER key from the keyboard are pressed. Here all the search results are listed and it is possible to double click the descriptor of interest to add it.

![](images/describe-search.png)

In the multiple selection case, the facet will be added into the Selected Elements box. In the single selection case, instead, the facet will be immediately added to the base term, and the application will return to the Describe Window.
At the end of this process the Describe Window will be again shown, where other facets can be added or the codes can be copied. In particular, once all the required facets are added and thus the final encoding is generated, the following actions can be performed from the describe window:

* Copying the full code with the “**Copy code**” button
* Copying only the interpreted code with the “**Copy description**” button
* Copying both the full code and the interpreted code (tab separated) with the “**Copy code+descr.**” button
* Closing the Describe Window with the “**Close window**” button.

## Description starting from a recently created code

For several reasons it is useful to reuse the code of a term which was already described recently. In this case, if the description is started from the base term, all the required facets need to be added each time, in order to reproduce the old code. This could be a relatively long procedure.
The “Recently described terms” function is basically a way to recover the codes of terms which the user has described recently, in order to avoid the long procedure discussed above. Moreover, this functionality allows also extending their code adding other facets, if more specific encodings are needed.
The recently described terms function can be accessed by right clicking anywhere in the main tree panel of the Tool. This will open the usual contextual menu, which allows selecting the “Recently described terms” menu item.
A new window will be opened, from which the recently encoded terms can be accessed and analysed.

![](images/recent-terms.png)

The window shows a list of the terms which were recently described with their full and interpreted codes; the list can be scrolled.
Additionally, the terms can be filtered using the search bar on the upper left. This search function is particular, because it is not subjected to the search options. In fact, for efficiency reasons it relies only on term names and interpreted code.

Once a recent term is selected, it is possible either to copy its codes or to load the term into the describe window using the “Load term in describe” button. Describing a recent term allows adding new facet descriptors or removing the old ones. It is clear that this procedure saves a lot of time if many similar items with slightly different characteristics need to be described.
Note that maintaining too many recent terms in memory could be useless and could hamper the efficiency of the tool, since the term list could be subjected to some slowdowns. For this reason, the default number of recently described terms which are stored is limited to fifteen. This number can be customized by accessing the Catalogue Preference window.

## Description from a pick-list

Similarly to what explained before, sometimes several terms could be repeatedly encoded with the same or slightly different codes. In particular, each domain owns many complex terms which are quite commonly used; therefore it is convenient to allow personalised coding lists to help encoding common terms for a specific domain, and to standardize the encoding itself.
Here comes in the concept of “pick-list”, which is a CSV file semicolon-separated, that may contain several complex terms which are common in a particular domain. These terms were already described; therefore they can be loaded (in analogy to the recently described terms) into the describe window to easily use the standard encoding or modifying it.

To understand how to import and set your pick-lists click [here](MainMenu#import-pick-list).

### Creating my own pick-list
A pick-list is a CSV semi-colon separated file; therefore it can be generated and easily edited by using a spreadsheet. In this section, it is explained how to create a correct pick-list by filling the right data into the right column of the CSV file.
A pick-list contains three mandatory columns. In particular, the fields are:

* **Level**: this is an integer which can take any value greater or equal than 1. This column is used for visualization purposes only. In fact, its value means “how much should this term be indented in the pick-list?”. This feature is useful to distinguish groups of terms with a sort of hierarchy. The default value is 1, which means no indentation.
* **Pick-list elements**: this is the name which will be visualized in the Pick-list Window to identify the term. Note that this name is not only used for visualization purposes, since the search inside the Pick-list window uses only this name as search field. Therefore, it could be useful to insert in the name keywords or codes which discriminate the terms, in order to be able to find what you need simply using the search bar function.
* **Pick-list code**: this is the encoding which contains the base term and all the explicit facet descriptors following the code standard pattern:

(baseTermCode#FacetHeader1.FacetCode1$FacetHeader2.FacetCode2$...)

Note that as usual the implicit facet descriptors should not be included in this encoding, because they are already present in the classification system. This field is used to load the base term and all the added facet descriptors into the Describe Window.
Once the pick-list is created, it is possible to import it. Then, this pick-list should be set as the favourite one, in order to be used. Note that if codes which do not exist in the catalogue are used, then the Tool will not allow loading these terms into the describe window.


