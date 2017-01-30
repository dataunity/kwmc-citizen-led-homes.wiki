# Downloading Bristol City Council map data
The Council [PinPoint](http://maps.bristol.gov.uk/pinpoint/) service is backed by an [ArcGIS server](http://maps.bristol.gov.uk/arcgis/rest/services/ext/localinfo/MapServer) which delivers map content.

There doesn't seem to be a WMS/WFS service for PinPoint, so it takes a bit longer to get the data. To download the map information and turn it into GeoGJSON (a common geographic format used on the web) follow the instructions [here](https://hub.qgis.org/wiki/17/arcgis_rest) (warning - requires GDAL installed and some technical ability).

Briefly, you find the layer you are interested in by browsing the ArcGIS server, then add `query?where=objectid+%3D+objectid&outfields=*&f=json` to the end of the url, e.g:
```
http://maps.bristol.gov.uk/arcgis/rest/services/ext/localinfo/MapServer/167/query?where=objectid+%3D+objectid&outfields=*&f=json
```

You then use a GDAL command to turn the url into a GeoJSON file locally, e.g:
```
ogr2ogr -f GeoJSON MyFile.json "http://maps.bristol.gov.uk/arcgis/rest/services/ext/localinfo/MapServer/167/query?where=objectid+%3D+objectid&outfields=*&f=json" OGRGeoJSON
```