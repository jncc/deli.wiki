> The OpenGIS® Web Map Service Interface Standard (WMS) provides a simple HTTP interface for requesting geo-registered map images from one or more distributed geospatial databases. 

http://www.opengeospatial.org/standards/wms

Geoserver is an open source server product that implements the WMS standards. We chose to use Geoserver in conjunction with our own implementation of one part of the WMS standards - the so-called GetCapabilities request. The GetCapabilites request functions for our purposes like a "list products" request - it tells the client what geospatial products (layers) are available from the WMS server and how to get them.

The reason for this is that WMS services are not friendly or even practical to use when the number of data products they offer is large, especially if the products are all similar and hard to differentiate, as in the case of satellite scenes.

We have not modified the Geoserver or its capabilities in any way. Instead of giving the user the "out-of-the-box" WMS GetCapabilities URL that it provides, we implement our own, which gives a custom and focussed view of the server's capabilities. 

https://creately.com/diagram/iyukdwns1/eN7SDXVKGT903ZYefabXiSBIQ%3D

Step 1.
-------
- The user interacts with the web app and selects the products (scenes) they are interested in. (WORK IN PROGRESS)
- The app generates a custom WMS link, such as `http://eo.jncc.gov.uk/wms/fS6Wn3X0nJcW`  This link effectively represents the products the user has selected. It is generated in the manner of a URL-shortener. A 12-character random key is stored in  in persistent storage as a key to an object representing the user's query. 

For example, a query object might look like 

`    {
          collections: ["s2-ard"],
          bbox:  [-15, 45, 15, 65],
          start: new Date("2016-05-01"),
          end:   new Date("2016-05-31"),
     }
`

Step 2.
-------
- The user pastes the custom WMS link into their GIS client. 
- The app responds with the custom list of data products with links to the products hosted on the Geoserver.

The query is retrieved from storage using the key in the link, and the WMS GetCapabilities XML response is generated containing the list of just those products matching the query.   

Step 3.
-------
- The GIS client requests data products from the URLs specified in the GetCapabilities XML response. In this case, the request is not passed to the Node.js server application, but passed directly and transparently to the Geoserver (via the Nginx reverse proxy).
- The Geoserver responds and serves the products.





