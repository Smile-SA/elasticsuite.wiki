#Faceting configuration

Each product attribute can also be configured when it is used as a facet in the search results and/or category view page.

On the attribute edition page in Magento back-office, following parameters can be modified :

![Facet configuration](static/facet-config.png)

Parameter                    | Default value  | Description
-----------------------------|----------------|------------
Facet coverage rate          |             90 | The minimum coverage rates of results by this attribute. <br/> Example, if set to 90% on the "Brand" attribute, the facet will be displayed only if 90% of the products in the search results or category have a brand.
Facet max. size              |             10 | The maximum number of values that will be displayed for this facet.
Facet sort order             |   Result count | This is how the facet values will be ordered. <br/><br/> <ul><li>**Result count** : Will order values according to their number of results (descending).</li><li> **Admin sort** : Values will be displayed as ordered in attribute's options values in Magento back-office.</li><li> **Name** : Values will be displayed alphabetically (ascending).</li><li> **Relevance** : Values are displayed by relevance.</li></ul>
