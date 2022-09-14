# Telemetry

Since releases [2.8.16](https://github.com/Smile-SA/elasticsuite/releases/2.8.16) [2.9.10](https://github.com/Smile-SA/elasticsuite/releases/2.9.10) and [2.10.9](https://github.com/Smile-SA/elasticsuite/releases/2.10.9) Elasticsuite is embedding a telemetry tracking mechanism.

That means, starting from this version, we’ll include a completely optional telemetry mechanism to understand how you are using this extension and where to focus our effort in improvement. 

On the first launch after the upgrade, you’ll see a lightbox offering you the opportunity to support this effort or not. Deactivation of the telemetry service will have no impact on the quality of the module, which will continue to serve you as always.

![Telemetry](static/telemetry_popin.png)

## Disable Telemetry

Telemetry can be disabled with 3 clicks by going to **Stores > Configuration > Elasticsuite > Tracking > Telemetry** and setting the *Enable Telemetry* parameter to *No* : 

![Disable Telemetry](static/disable-telemetry.png)

## Telemetry data

We want to be completely transparent about what we plan to collect and how, so here is a list of collected informations : 

| Name                                                   | Details                                              | Examples                                                                                      |
| ------------------------------------------------------ | ---------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **All pages**                                          |
| type.identifier                                        | type of current page                                 | catalog\_category\_view<br>checkout\_onepage\_success<br>...                                  |
| type.label                                             | label for type of current page                       | Catalog Category<br>Quick Search Form<br>...                                                  |
| store\_id                                              | store id of the current store                        | 1                                                                                             |
| locale                                                 | locale of the current store                          | fr\_FR                                                                                        |
| session.uid                                            | User id (short-term cookie) of the current session   | 8e34df31-0a10-3e87-c28d-9d1ceffe8ce1                                                          |
| session.vid                                            | Visitor id (long-term cookie) of the current session | d543ef89-6831-7326-6c36-c92288d7db5f                                                          |
| customer.age | Customer Age                            | 33 _* (only applicable when logged-in)_                                                     |                                                                                               |
| customer.gender | Customer Gender                      | male _* (only applicable when logged-in)_                                                     |                                                                                               |
| customer.country | Customer Country                    | France _* (only applicable when logged-in)_                                                    |     
| customer.state | Customer State                        | Gironde _* (only applicable when logged-in)_                                                    |                   
| customer.zipcode | Customer Zip code                   | 33000 _* (only applicable when logged-in)_                                               |            
| referrer.domain                                        | Referrer domain                                      | [elasticsuite.io](http://elasticsuite.io/)                                                    |
| referrer.page                                          | Referrer page                                        | [https://elasticsuite.io/features](https://elasticsuite.io/features)                          |
| url                                                    | Current url                                          | [https://myshop/red-shoes.html](https://myshop/red-shoes.html)                                |
| domain                                                 | Current domain                                       | [myshop.com](http://myshop.com/)                                                              |
| title                                                  | Current page title                                   | Nike Red Shoes - Myshop shoes shop                                                            |
| resolution.x                                           | Screen width                                         | 1024                                                                                          |
| resolution.y                                           | Screen height                                        | 768                                                                                           |
| **CMS Pages**                                          |
| cms.identifier                                         | identifier of CMS page                               | about-us<br>home<br>...                                                                       |
| cms.title                                              | title of CMS page                                    | About us<br>Homepage<br>...                                                                   |
| **Category Pages**                                     |
| category.id                                            | numeric id of category                               | 38                                                                                            |
| category.path                                          | Category Path (numeric) in Magento                   | 1/2/138/1256                                                                                  |
| category.label                                         | Name of the Category                                 | Shorts                                                                                        |
| category.breadcrumb                                    | Breadcrumb of the Category                           | Men | Bottoms | Shorts                                                                        |
| Search Result Page                                     |
| search.query                                           | In search results, the search query                  | red shoes                                                                                     |
| search.is\_spellchecked                                | If the query is spellchecked                         | 1                                                                                             |
| **Listing pages : Category Pages and Search Result Pages** |
| product\_list.page\_count                              | Page number for product listing                      | 12                                                                                            |
| product\_list.product\_count                           | Total number of product in a listing                 | 194                                                                                           |
| product\_list.current\_page                            | Current page of a listing                            | 1                                                                                             |
| product\_list.sort\_order                              | Sort order of a listing                              | price                                                                                         |
| product\_list.sort\_direction                          | Direction for sort order of a listing                | asc                                                                                           |
| product\_list.display\_mode                            | Display mode of a listing (grid or list)             | grid                                                                                          |
| product\_list.filter.<attribute>                       | Applied filter in a listing                          | product\_list.filters.price=75-501<br>product\_list.filters.manufacturer= 'Salomon|Rossignol' |
|                                                        | Labels of applied filters (not attribute code)       | Prix=75-501<br>Marque=Salomon|Rossignol                                                       |
| **Product View page**                                  |
| product.id                                             | numeric id of a product                              | 269                                                                                           |
| product.label                                          | Name of the product                                  | Nike Red Shoes                                                                                |
| product.sku                                            | SKU of the product                                   | 123458ABC                                                                                     |
| product.crosssell.sku                                  |                                                      |                                                                                               |
| product.upsell.sku                                     |                                                      |                                                                                               |
| product.crossell.enabled                               |                                                      |                                                                                               |
| product.crossell.enabled                               |                                                      |                                                                                               |
| **Order Success page**                                |
| order.subtotal                                         | Subtotal of the order                                | 10.0000                                                                                       |
| order.discount\_total                                  | Amount of discount of the order                      | 10.0000                                                                                       |
| order.shipping\_total                                  | Amount of shipping fees of the order                 | 10.0000                                                                                       |
| order.grand\_total                                     | Grand total of the order                             | 10.0000                                                                                       |
| order.shipping\_method                                 | Carrier code of the order                            | colissimo\_colissimo                                                                          |
| order.payment\_method                                  | Payment method of the order                          | checkmo                                                                                       |
| order.salesrules                                       | Sales rules applied on the order                     | 1,36,68                                                                                       |
| order.items.\*X\*.sku                                  | SKU of the product ordered                           | 123458ABC                                                                                     |
| order.items.\*X\*.product\_id                          | numeric id of the product ordered                    | 269                                                                                           |
| order.items.\*X\*.qty                                  | qty ordered                                          | 1                                                                                             |
| order.items.\*X\*.price                                | unit price of the product                            | 10.0000                                                                                       |
| order.items.\*X\*.row\_total                           | row total (price \* qty) of the ordered product      | 10.0000                                                                                       |
| order.items.\*X\*.label                                | Name of the product                                  | Nike Red Shoes                                                                                |
| order.items.\*X\*.salesrules                           | Sales rules applied on the ordered product           | 1,3                                                                                           |
| order.items.\*X\*.category\_ids                        | Category Ids of the ordered product                  | 1,2,138,1256                                                                                  |
