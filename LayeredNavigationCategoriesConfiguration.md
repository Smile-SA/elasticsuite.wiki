# Layered Navigation configuration in Categories

ElasticSuite allows you to **customize layered navigation configuration of each category**.

## How to.

On a category edit page, you can access the **Display Settings** tab.

Under this tab you will see a new entry called **Layered Navigation Filters**

Please note this entry only appear on existing categories. You will not see the Layered Navigation Filters entry when creating a category.

![Layered Navigation Configuration](static/facet-by-category.png)

This grid will allow you to customize filterable attributes for the current category.

### Manage filter position

The first main thing is that you are able to **change the position of each filter**. By default, each filter is using the global _position_ value which has been defined inside **Stores > Attributes > Product** page.

Here you will be able to reorganize them so they will fit better with this category.

This is useful if your store is selling a large variety of products : "Author" and "Theme" attributes will be set on top for books related categories, but they have no sense on DVD related categories.

To reorder the filters just click on the **Pinned** switch on the right column : the filter will be moved on top of the list.

You will then be able to reorganize pinned items via **drag-and-drop** to perfectly fit the ordering that suits you best for this category.

When you unpin an item, it will take back its original position.

![Pin / Upin filter](static/pin-move-filter.gif)

### Manage filter display

The other point here is that you will be able to configure how the filter will be displayed for this category.

The default value of each fields are the one that have been set for this attribute in [the attribute faceting configuration](Attribute-configuration#faceting-configuration)

Parameter                                     | Default value              | Description
----------------------------------------------|----------------------------|--------------------------------------------------------------
Display Mode                                  |                       Auto | This is how the filter will be displayed. <br/><br/> <ul><li>**Auto** : The filter will be displayed according to its coverage rate. This is the standard behavior and will automatically hide filter if it's not really relevant (not covering enough products) for the category.</li><li> **Always displayed** : The filter will be always displayed and not take the coverage rate into account.</li><li> **Always hidden** : This filter will never be displayed in this category, even if it could have been relevant.</li></ul>
Facet coverage rate                           | The attribute global value | The minimum coverage rates of results by this attribute. <br/> Example, if set to 90% on the "Brand" attribute, the facet will be displayed only if 90% of the products in this category have a brand. <br/> You can edit this one in combination with **Display Mode : auto** to widen or reduce the minimum coverage rate for an attribute on the current category.
Facet max. size                               | The attribute global value | The maximum number of values that will be displayed for this facet. If the attribute features more values than this limit, a **Show more** button will be displayed after the values listing.
Facet sort order                              | The attribute global value | This is how the facet values will be ordered. <br/><br/> <ul><li>**Result count** : Will order values according to their number of results (descending).</li><li> **Admin sort** : Values will be displayed as ordered in attribute's options values in Magento back-office.</li><li> **Name** : Values will be displayed alphabetically (ascending).</li><li> **Relevance** : Values are displayed by relevance.</li></ul>

If you want to reset the value of a field to it's default value, just check the _Use Default_ checkbox and save your category.
