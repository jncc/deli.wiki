
We are working on a proof-of-concept WMS service for Sentinel-2 analysis-ready data. The aim of this implementation is to make a WMS service that is practical and convenient to use. 

As a user, you will use our web app to choose which data products you are interested in. Perhaps you are only interested in a particular area between a particular date range. The appc will then give you a **custom link** giving you access to just those data products you are interested in. 

Instead of having to look through the whole list, which will quickly become impractical as the number of Sentinel data products grow, the link will give you a smaller selection of products.

For example, the following selection is likely to be too big to be useful.

#### All the products we currently have available
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/fulldemo 

The following links are examples of custom links. When we have built the app, links like this will be generated in response to your choice of filtering. You will be able to copy and paste them into your GIS tool of choice.  Imagine you were interested in a particular month:

#### All the products we currently have available for May 2016
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/may2016demo

#### All the products we currently have available for June 2016
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/june2016demo

We haven't implemented a custom WMS service before and there may be any number of things we haven't got right in the implementation. We'd be very grateful if you would check that these WMS links work as you would expect as a GIS user in your client tool of choice (e.g. Arc or QGIS).

Any feedback, positive or negative, would be much appreciated!