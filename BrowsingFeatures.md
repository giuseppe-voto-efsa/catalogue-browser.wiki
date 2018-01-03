![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)
# Browsing features

# Browsing using the tree structure
The EFSA catalogues browser displays the terms of a catalogue using a tree structure. The logic of this structure is simple and can be summarized in four points:

* A parent term is an element which includes one or more indented terms under it;

* The indented terms are called children of the parent term;

* A term could be both a parent and a child;

* As the higher levels of the tree are opened (i.e. you go deeper in the ‘branch’), then detailed terms will appear until the last level term is reached (‘leaf’).

## Expanding and collapsing the tree
The catalogue terms can be browsed by expanding and collapsing the tree nodes, which means opening and closing branches of terms. The children of a parent term can be visualized simply by left clicking the white arrow placed in the left of the term name. Similarly, opened children of a parent term can be closed by left clicking again the black arrow.

![](images/tree-open.png)

Another way to browse the tree is by using the View button in the main menu of the Tool. In fact, here it is possible to:

* Collapse the navigation tree (i.e. all the opened elements of the main tree will be closed) by clicking the Collapse Tree button;

* Expand or collapse a node, that is, all the terms that are under the selected term in the tree will be expanded or closed respectively, by clicking the Expand Node and Collapse Node buttons.

In the case of Expand node or Collapse node, the highlighted node is intended to be the target; more than one node may be opened with a single click by highlighting them all keeping CTRL pressed.

## Tree contextual menu

The tree provides also additional features through its contextual menu:

* **See in other hierarchies**; open the selected term in one of the hierarchies which contain it

* **Copy term code**; copy the code of the term in the clipboard

* **Copy term code and name**; copy the term code and its name (tab-separated) in the clipboard

If the opened catalogue contains facets terms, then these additional functions are enabled:

* **Copy term full code and name**; copy the term full code (i.e. the code also includes the implicit facets codes) and its name (tab-separated) in the clipboard

* **Describe**; describe a term by adding facets to it by clicking the “Describe” button (see Section 6.1);

* **Recently described terms**; open the recently described terms window (see Section 6.2);

* **Favourite picklist**; open the favourite pick-list window (see Section 6.3);

* Search the selected term in the pick-list terms and facets;

![](images/tree-menu.png)

# Browsing using the hierarchy selector
The hierarchy selector is basically an object which allows changing the hierarchy to visualize in the terms tree. More precisely, the “Hierarchies” button should be pressed view a base hierarchy. Otherwise the “Facets” button should be chosen, in order to display a facet hierarchy. Then, it is possible to open the list box to choose the desired hierarchy/facet.

![](images/hierarchy-selector.png)


## Terms view settings
The visualization of the terms in the main tree can be customized, as shown in Figure 16. These settings are located at the right of the hierarchy selector. In particular, three different visualization settings can be enabled or disabled:

* **Hide deprecated terms**; if enabled the deprecated terms will not be shown in the tree;

* **Hide not in use terms**; if enabled dismissed terms (i.e. non reportable terms which do not have reportable children) will not be shown in the tree;

* **Hide terms codes**; if enabled the code of the terms will be removed from the tree, in order to make clearer the visualization.

![](images/term-view-settings.png)

## Seeing terms information

The tool provides a way to read the information contained in each term. In particular, it is sufficient to select a term in the main tree and all the term information will be displayed in the right side of the tool. The data are subdivided into three tabs, which are:

* **Term naming and definition**; general information about the selected term, as its name, scope notes and its implicit attributes;

* **Implicit facets**; if the catalogue contains implicit facets, then you can see the implicit facets of the selected term in this tab;

* **Reportability**; information about the parent child relationship of the selected term among all the hierarchies in which it is present.

### Term naming and definition tab

The term naming and definition tab is the most important part of the term information. In fact, this tab shows:

* **Type of term**; if the type of term attribute is defined for the current catalogue, then its value will be shown in the text box in the upper left. The type of term identifies the major category of the selected term.

* **Level of detail**; if the level of detail attribute is defined for the current catalogue, then its value will be shown in the text box in the upper right. Moreover, a representative icon near the terms names will be also shown in the tree panel. The level of detail identifies how much the term is accurate in describing the related object for report purposes.

* **Term code**; the code which identifies the term in the catalogue.

* **Term extended name**; the complete name of the term.

* **Displayed as**; a short version of the term name. If present, this is the name which is displayed in the tree panel; otherwise the extended name will be shown.

* **Scope notes and links**; a box which shows additional information related to the selected term subdivided in scope notes (i.e. a description of the term) and links (i.e. URLs which can be clicked to get further details of the term using your Internet Browser).

* **Implicit Attributes**; a list of implicit attributes of the term. These fields are catalogue-dependent and they can contain several types of information. For example, considering the FoodEx2 catalogue, the implicit attributes will contain scientific names, common names and additional codes.

![](images/term-naming.png)

### Term implicit facets tab

The implicit facets tab shows all the implicit facets of the selected term. In particular, both inherited facets and facets directly related to the selected term are shown. Note that if the catalogue does not contain any facet, this tab will be empty.


![](images/term-implicit-facets.png)

### Term reportability tab

The tab Reportability basically represents the parent child relationship between a parent term and a child term in a specific hierarchy. Moreover it specifies also if the related child term is reportable or not in the considered hierarchy.
All these information can be analysed in the “Reportability” tab. In particular, the reportabilities of the term selected in the main tree are displayed. As Figure 24 shows, the reported information is:

1. **Parent term**; this is the term which is the parent of the child term in the related hierarchy (see 1). Note that the parent term could also be a hierarchy, in case of root terms (i.e. terms in the first level of the tree);

2. **Hierarchy/Facet**; this represents which hierarchy is considered for the current reportability;

3. **Reportable**; this is a flag which indicates if the child term is reportable or not in the related hierarchy (see 1);

4. **Order among siblings**; this is an integer number which defines, given a parent term, the order of its children. In particular, in this table it is shown the order of the child term under the parent term (see 2) in the related hierarchy (see 1).

![](images/term-reportability.png)