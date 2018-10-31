![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The tool provides a powerful and flexible search function to quickly find specific terms through a catalogue. The principle search function is accessible from the main page of the Catalogue browser and it allows searching several fields related to the terms. A search can be executed in different ways, but the most common one consists in searching a term through its name or a part of it. Remember that terms can be searched through any names, codes and implicit attributes values (or a substring of them) related to them but not through the scope notes. The search can also be restricted to just some fields (e.g. code and name) by setting the options in the Search Options window.

![](images/search1.png)

Another core feature which is provided by the search function is the search methodology. More precisely, three different search strategies are available:
* **Exact Match:** the tool searches the given keywords as a single string, exactly as they are written; in this case, the order of the keywords is relevant
* **Any Word:** the tool searches all the terms which contain at least one of the written keywords. Please, note that the order of keywords is not relevant
* **All Words:** the tool searches all the terms, which contain all the written keywords. Please, note that the order of keywords is not relevant. 

![](images/search2.png)

Moreover, it is possible to customize also the search scope using the highlighted radio buttons near the bar:
* **Current hierarchy:** search in the currently opened hierarchy, this is the default

* **All hierarchies:** search in all the available hierarchies and facets lists (the search is performed on the complete terminology)

The search results will be listed in the table below the search panel. If a term contained in the search results box is selected, then the tree will show it in the current hierarchy (if present). If the term is not present in the current hierarchy, no automatic action is performed. Nonetheless, a term in the search results box can be right clicked, in order to open a contextual menu, which will allow opening the term in any of the hierarchies/facet lists where it is in use. 

![](images/search3.png)

## Search Preferences
The Catalogue browser provides the user with a way to customise the search results. More precisely, you can choose which type of terms should be included in the results, and which fields of the terms have to be taken into consideration while searching keywords inside the terms. For example, you can choose to display only results for raw primary commodities terms, and to search keywords only in a subset of additional fields of the term, as scientific names. You can access the search preferences through the main menu **Tools → Search Preferences**. You can choose which type of terms to visualise in the search results (Filter by type of term) and which additional fields should be analysed in the search (Search also in implicit attributes). Please, note that these are general search options; therefore, they will be used in each search panel of the Catalogue browser (except while searching picklists and recently described terms).

![](images/search4.png)

## Search example of usage

* Example of **Exact Match** search using “kiwi” and “frui” as search keywords. The tool retrieves all the terms which contain in full “kiwi” and “frui”. This means that searching “kiwi ruit” (f is missing) will not find the term called “kiwi fruits”. 

  ![](images/search-exact.png)

* Example of **Any Word** search with “kiwi” and “ruit” as search keywords. The tool retrieves all the terms which contain at least one of the keywords. This means that the Tool will return all the terms that contains the word “kiwi” or the word “ruit”. Note that in this case even if the ‘f’ of ‘fruit’ is missing, nevertheless all the terms are found, because the two keywords are searched independently.

  ![](images/search-any.png)

* Example of **All Words** search with “kiwi” and “frui” as search keywords. The Tool retrieves all the terms which contain both the keywords. Practically, this search method relaxes the constraint imposed by the Exact Match method.

  ![](images/search-all.png)


<p align="right">
   <a href="Tree-Term-Panel">Next</a>
</p>
<p align="right">
   <a href="MainMenu">Previous</a>
</p>