WMS 

> The OpenGIS® Web Map Service Interface Standard (WMS) provides a simple HTTP interface for requesting geo-registered map images from one or more distributed geospatial databases. 

http://www.opengeospatial.org/standards/wms

https://creately.com/diagram/iyukdwns1/eN7SDXVKGT903ZYefabXiSBIQ%3D

Step 1.
-------
- The user interacts with the web app and selects the products (scenes) they are interested in.
- The app generates a custom WMS link 

Step 2.
-------
- The user pastes the custom WMS link into their GIS client.
- The app responds with the custom list of data products with links to the products hosted on the Geoserver.

Step 3.
-------
- The GIS client requests data products directly from the Geoserver (via a passthrough reverser proxy).
- The Geoserver responds and serves the products.





