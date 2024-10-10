Welcome to the agol-imagery wiki!

Here are the different resources that we need to use for this project:

### Generate Direct Access URL
https://developers.arcgis.com/python/latest/api-reference/arcgis.raster.utils.html#generate_direct_access_url

### Manage Multidimensional Raster
https://developers.arcgis.com/python/latest/api-reference/arcgis.raster.analytics.html#manage_multidimensional_raster

Concept:
Existing Hosted Tiled Imagery Layer (A).  You want to append a new dimension, time slice/depth slice (B) to A.  B is in CRF format.  You use the generate direct access url to get a token and access the azure blob storage container that is connected to your arcgis online account.  You upload B to the azure blob storage container.  You can do this by 

Others?
https://learn.microsoft.com/en-us/rest/api/storageservices/blob-service-rest-api

## There was a link that we stumbled on with Jie about getting the raster into the Azure blob container.  Not copy raster but a different method... what was that? Gonzalo, Mark, Raf?
