ToDo
+ google tilemaps from images :
https://gis.stackexchange.com/questions/16986/steps-to-creating-a-geotiff

Thanks everyone for the assistance! After a bit of tinkering around here's what I ended up doing (for anyone else who stumbles upon this):

Convert image to .tif via ImageMagick (included on the CentOS system I'm using).
Used libgeotif's listgeo to extract the metadata from an example GeoTIFF using a similar coordinate/projection space.
Worked out what the world file values should be.
Using the reverse-engineered metadata and the world file I created, installed the GeoTIFF metadata using libgeotif's geotifcp.
Opened the image in Google Earth and it snapped to the right spot/orientation. Worked like a charm!


+ Marker on map: center camera on marker, set an event or variable in the other Three Scene: animate the timeline marker

***
* content dynamisch laden na klikken Marker 
  * https://css-tricks.com/dynamic-page-replacing-content/
  * https://stackoverflow.com/questions/45030059/how-to-dynamically-load-content-into-div-using-javascript/45030819
  * https://stackoverflow.com/questions/14735762/load-html-page-dynamically-into-div-with-jquery
  * https://code-boxx.com/display-dynamic-content-html/
---
* Demo van AR met IMAGE
* Demo van AR met GPS
* Een 360 foto waar je doorheen kan scrollen en waar in informatie zit
