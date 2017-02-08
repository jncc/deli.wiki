> The OpenGIS® Web Map Service Interface Standard (WMS) provides a simple HTTP interface for requesting geo-registered map images from one or more distributed geospatial databases. 

http://www.opengeospatial.org/standards/wms

Geoserver is an open source server product that implements the WMS standards. We chose to use Geoserver in conjunction with our own implementation of one part of the WMS standards - the so-called GetCapabilities request. The GetCapabilites request functions for our purposes like a "list products" request - it tells the client what geospatial products (layers) are available from the WMS server and how to get them.

The reason for this is that WMS services are not friendly or even practical to use when the number of data products they offer is large, especially if the products are all similar and hard to differentiate, as in the case of satellite scenes.

We have not modified the Geoserver or its capabilities in any way. Instead of giving the user the "out-of-the-box" WMS GetCapabilities URL that it provides, we implement our own, which gives a custom and focussed view of the server's capabilities. 

We therefore implement our 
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





