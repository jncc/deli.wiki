
We are working on a proof-of-concept WMS service for Sentinel-2 analysis-ready data. The aim of this implementation is to make a WMS service that is practical and convenient to use. 

As a user, you will be given a **custom link** giving you access to just those data products you are interested in. Instead of having to look through the whole list, which will quickly become impractical as the number of Sentinel data products grow, the link will give you a smaller selection of products.

For example, this list is likely to be too big to use.

#### All the products we currently have available
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/fulldemo 

Here are some demo custom links (imagine you were interested in a particular month).

#### All the products we currently have available for May 2016
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/may2016demo

#### All the products we currently have available for June 2016
`WMS` http://deli-live.eu-west-1.elasticbeanstalk.com/wms/june2016demo

We are not GIS specialists and there may be any number of things we haven't got right in the implementation. We'd be very grateful if you would check that these WMS links work as you would expect as a GIS user in your client tool of choice (e.g. Arc or QGIS).

Any feedback, positive or negative, would be much appreciated!