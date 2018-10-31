![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The EFSA Catalogue browser displays the terms of a catalogue using a tree structure. The logic of this structure is simple and can be summarised in four points:
* A parent term is an element which includes one or more indented terms under it
* The indented terms are called children of the parent term
* A term could be both a parent and a child.
As the higher levels of the tree are opened (i.e. you go deeper in the ‘branch’), then detailed terms will appear until the last level term is reached (‘leaf’).

![](images/tree.png)

## Expanding and collapsing the tree
The catalogue terms can be browsed by expanding and collapsing the tree nodes, which means opening and closing branches of terms. The children of a parent term can be visualised simply by left clicking the white arrow placed in the left of the term name. Similarly, opened children of a parent term can be closed by left clicking again the black arrow.

![](images/tree-open.png)

## Tree contextual menu
The tree provides also additional features through its contextual menu:

* **See in other hierarchies**; open the selected term in one of the hierarchies which contain it

* **Copy term code**; copy the code of the term in the clipboard

* **Copy term code and name**; copy the term code and its name (tab-separated) in the clipboard

If the opened catalogue contains facets terms, then these additional functions are enabled:

* **Copy term full code and name**; copy the term full code (i.e. the code also includes the implicit facets codes) and its name (tab-separated) in the clipboard

* **Describe**; describe a term by adding facets to it by clicking the “Describe” button (see [Describe window](Describe-Window#description-starting-from-base-term));

* **Recently described terms**; open the recently described terms window (see [Describe window](Describe-Window#description-starting-from-a-recently-created-code));

* **Favourite picklist**; open the favourite pick-list window (see [Setting favourite pick-list](MainMenu#favourite-pick-list));

* Search the selected term in the pick-list terms and facets;

![](images/tree-menu.png)

# Hierarchy selector
The hierarchy selector is basically an object which allows changing the hierarchy to visualise in the terms tree. The ‘Hierarchies’ are selected to view a base hierarchy and the ‘Facets’ to display a facet hierarchy. Then, it is possible to open the list box to choose the desired hierarchy/facet. 

![](images/hierarchy-selector.png)

## Terms view settings
The visualisation of the terms in the main tree can be customised. These settings are located at the right of the hierarchy selector. In particular, three different visualisation settings can be enabled or disabled:

* **Hide deprecated terms:** if enabled the deprecated terms will not be shown in the tree

* **Hide not in use terms:** if enabled dismissed terms (i.e. non reportable terms which do not have reportable children) will not be shown in the tree;

* **Hide terms codes:** if enabled the code of the terms will be removed from the tree, in order to make clearer the visualization.

![](images/term-view-settings.png)


<p align="right">
   <a href="Term-Information-Panel">Next</a>
</p>
<p align="right">
   <a href="SearchPanel">Previous</a>
</p>