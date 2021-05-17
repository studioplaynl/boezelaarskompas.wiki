* Rounded corners

  * https://jsfiddle.net/MichaelDolphin/0n2phL8d/2/

  * https://stackoverflow.com/questions/16292026/css3-rounded-corner-with-google-map

* Google Maps API OVERVIEW

  * https://developers.google.com/maps/documentation/javascript/overview#Inline

  * create project : aardappeloproer1917
  * enable billing, setup a billing alert of €1/month https://console.cloud.google.com/billing/01CA83-831514-BABF85/budgets?project=aardappeloproer1917
  * enable javascript API, API list: https://console.cloud.google.com/google/maps-apis/api-list?project=aardappeloproer1917
  * create API KEY (secret)
  * API key restricted to boezelaar.mailcenter.eu

* made a test google map http://boezelaar.mailcenter.eu/map_test.html 

  * https://developers.google.com/maps/documentation/javascript/adding-a-google-map#all

* map styles 
"Most developers can use the basic map types noted below. However, you can also modify the presentation of existing map types using Styled Maps or define your own map tiles using custom map types. When providing custom map types, you will need to understand how to modify the map's Map Type Registry."

  * made a tilt satellite map as an example

* Styled Maps

Standard maps are rasterized.

The StyledMapType allows you to customize the presentation of the standard Google base maps, changing the visual display of such elements as roads, parks, and built-up areas to reflect a different style than that used in the default map type.

For more information about the StyledMapType, see the guide to styled maps. https://developers.google.com/maps/documentation/javascript/styling

Test map id: 23f54df8595a653e

---

* Custom Map Types

The Maps JavaScript API supports the display and management of custom map types, allowing you to implement your own map imagery or tile overlays.

Several possible map type implementations exist within the Maps JavaScript API:

Standard tile sets consisting of images which collectively constitute full cartographic maps. These tile sets are also known as base map types. These map types act and behave like the existing default map types: roadmap, satellite, hybrid and terrain. You can add your custom map type to a Map's mapTypes array to allow the UI within the Maps JavaScript API to treat your custom map type as a standard map type (by including it in the MapType control, for example).
Image tile overlays which display on top of existing base map types. Generally, these map types are used to augment an existing map type to display additional information and are often constrained to specific locations and/or zoom levels. Note that these tiles may be transparent, allowing you to add features to existing maps.
Non-image map types, which allow you to manipulate the display of map information at its most fundamental level.
Each of these options relies on creating a class that implements the MapType interface. Additionally, the ImageMapType class provides some built-in behavior to simplify the creation of imagery map types.

https://developers.google.com/maps/documentation/javascript/coordinates