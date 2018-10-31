![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The tool provides a way to read the information contained in each term. In particular, it is sufficient to select a term in the main tree and all the term information will be displayed in the right side of the tool. The data are subdivided into three tabs, which are:
* **Term naming and definition:** general information about the selected term, as its name, scope notes and its implicit attributes
* **Implicit facets:** if the catalogue contains implicit facets, then you can see the implicit facets of the selected term in this tab
* **Reportability:** information about the parent child relationship of the selected term among all the hierarchies in which it is present.

![](images/term-naming.png)

### Term naming and definition tab

The term naming and definition tab is the most important part of the term information, it shows:

* **Type of term:** if the type of term attribute is defined for the current catalogue, then its value will be shown in the text box in the upper left. The type of term identifies the major category of the selected term
* **Level of detail:** if the level of detail attribute is defined for the current catalogue, then its value will be shown in the text box in the upper right. Moreover, a representative icon near the terms names will be also shown in the tree panel. The level of detail identifies how much the term is accurate in describing the related object for report purposes
* **Term code:** the code which identifies the term in the catalogue
* **Term extended name:** the complete name of the term
* **Displayed as:** this is a short version of the term name. If present, this is the name, which is displayed in the tree panel; otherwise the extended name will be shown
* **Scope notes and links:** a box that shows additional information related to the selected term subdivided in scope notes (i.e. a description of the term) and links (i.e. URLs which can be clicked to get further details of the term using your Internet Browser)
* **Implicit Attributes:** a list of implicit attributes of the term. These fields are catalogue-dependent and they can contain several types of information. For example, considering the MTX (FoodEx2 Matrix) catalogue, the implicit attributes will contain scientific names, common names and additional codes.

![](images/term-naming.png)

### Term implicit facets tab

The implicit facets tab shows all the implicit facets of the selected term. In particular, both inherited facets and facets directly related to the selected term are shown. Please, note that if the catalogue does not contain any facet, this tab will be empty.

![](images/term-implicit-facets.png)

### Term reportability tab

The Reportability tab represents the parent-child relationship between a parent term and a child term in a specific hierarchy. Moreover, it defines if the related child term is reportable or not in the considered hierarchy. All these information can be analysed in the ‘Reportability’ tab where the reportabilities of the selected term are displayed in the main tree. The reported information is:

* **Parent term:** this is the term which is the parent of the child term in the related hierarchy. Note that the parent term could also be a hierarchy, in case of root terms (i.e. terms in the first level of the tree)
* **Hierarchy/Facet:** this represents which hierarchy is considered for the current Reportability
* **Reportable:** this is a flag which indicates if the child term is reportable or not in the related hierarchy
* **Order among siblings:** this is an integer number which defines, given a parent term, the order of its children. In particular, in this table it is shown the order of the child term under the parent term in the related.

![](images/term-reportability.png)


<p align="right">
   <a href="Describe-Window">Next</a>
</p>
<p align="right">
   <a href="Tree-Term-Panel">Previous</a>
</p>