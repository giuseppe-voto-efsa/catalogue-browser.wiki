![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)
# Tree panel

![](images/tree-panel.png)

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

* **Describe**; describe a term by adding facets to it by clicking the “Describe” button (see [Describing terms](DescribingTerms#description-starting-from-base-term));

* **Recently described terms**; open the recently described terms window (see [Describing terms](DescribingTerms#description-starting-from-a-recently-created-code));

* **Favourite picklist**; open the favourite pick-list window (see [Setting favourite pick-list](MainMenu#favourite-pick-list));

* Search the selected term in the pick-list terms and facets;

![](images/tree-menu.png)

# Hierarchy selector
The hierarchy selector is basically an object which allows changing the hierarchy to visualize in the terms tree. More precisely, the “Hierarchies” button should be pressed view a base hierarchy. Otherwise the “Facets” button should be chosen, in order to display a facet hierarchy. Then, it is possible to open the list box to choose the desired hierarchy/facet.

![](images/hierarchy-selector.png)


## Terms view settings
The visualization of the terms in the main tree can be customized, as shown in Figure 16. These settings are located at the right of the hierarchy selector. In particular, three different visualization settings can be enabled or disabled:

* **Hide deprecated terms**; if enabled the deprecated terms will not be shown in the tree;

* **Hide not in use terms**; if enabled dismissed terms (i.e. non reportable terms which do not have reportable children) will not be shown in the tree;

* **Hide terms codes**; if enabled the code of the terms will be removed from the tree, in order to make clearer the visualization.

![](images/term-view-settings.png)