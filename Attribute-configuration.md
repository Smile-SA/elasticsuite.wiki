# Attributes configuration

### Search Configuration

Each product attribute can be configured to be used in Search and/or Catalog Layered Navigation.

On the attribute edition page in Magento back-office (**Store > Attributes > Product**), following parameters can be modified on the **Storefront Properties** tab :

![Attribute configuration](static/attribute-config.png)

Parameter                                | Default value  | Description
-----------------------------------------|----------------|------------
Use in Search                            |             No | If the attribute is used for product search. Eg : Setting it to "Yes" for the "Color" attribute allows to obtain result when searching on "blue hoodie" or "red jacket".
Search Weight                            |              1 | The weight of this attribute in search.
Used in spellcheck                       |             No | When set to "Yes", the engine will compute spellchecking (see [Spellchecking](https://github.com/Smile-SA/elasticsuite/wiki/FulltextSearchEngine#fuzziness-configuration)) on this attribute values.
Used in autocomplete                     |             No | When set to "Yes", the engine will search only on this attributes values when building autocomplete results. <br/> **This feature is not implemented yet and will be soon.**
Display in autocomplete                  |             No | When set to "Yes", values of this attributes will be shown in autocomplete results. <br/> **This feature is not implemented yet and will be soon.**
Visible in Advanced Search               |             No | Actually has no effect since the advanced search is not implemented yet.
Use in Layered Navigation                |             No | Set this to "Filterable (with results)" to display this attribute as a search filter (facet) on the Catalog Navigation pages.
Use in Search Results Layered Navigation |             No | Set this to "Yes" to display this attribute as a search filter (facet) on the Search Result pages.

You can refer to the following section to enhance the faceting configuration.

### Faceting configuration

Each product attribute can also be configured when it is used as a facet in the search results and/or category view page.

On the attribute edition page in Magento back-office, following parameters can be modified :

![Facet configuration](static/facet-config.png)

Parameter                                     | Default value  | Description
----------------------------------------------|----------------|------------
Facet coverage rate                           |             90 | The minimum coverage rates of results by this attribute. <br/> Example, if set to 90% on the "Brand" attribute, the facet will be displayed only if 90% of the products in the search results or category have a brand.
Facet max. size                               |             10 | The maximum number of values that will be displayed for this facet. If the attribute features more values than this limit, a **Show more** button will be displayed after the values listing.
Facet sort order                              |   Result count | This is how the facet values will be ordered. <br/><br/> <ul><li>**Result count** : Will order values according to their number of results (descending).</li><li> **Admin sort** : Values will be displayed as ordered in attribute's options values in Magento back-office.</li><li> **Name** : Values will be displayed alphabetically (ascending).</li><li> **Relevance** : Values are displayed by relevance.</li></ul>
