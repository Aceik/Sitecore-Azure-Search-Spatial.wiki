This page assumes that you [have already installed the core Sitecore Package.](05-Installing-Sitecore-Package) and not the spatial demo package. After installing the core package if you then want to use its features you can follow these steps: 

## Setup
1. Create a new template that inherits from the following templates 
* /sitecore/templates/Foundation/Spatial/_hasCoordinate
* /sitecore/templates/Foundation/Spatial/_hasPlaceName

2. Create a number Sitecore items (buckets if more than 100) that will contain searchable co-ordinates. 
* Update the file /App_Config/Include/Foundation/Foundation.CloudSpatialSearch.config to include the ID of your new template. 
`<include hint="list:AddIncludedTemplate">`
* In the same file include any other fields you would like indexed under:
`<include hint="list:AddIncludedField">`

3. Re-Index and make sure GeoJson data has been stored in the Azure Search Index.  (check via the Azure portal)

## Development

Searching can be done via 
`Aceik.Foundation.CloudSpatialSearch.IndexRead.Searching.Services.SpatialSearchService`
or
`Aceik.Foundation.CloudSpatialSearch.IndexRead.Searching.Services.SpatialSearchToLinqService`

Both of these implement the interface ISpatialSearchService

- SpatialSearchService: Directly queries the Azure Search Index. Ordering and results limits are all adjustable.

- SpatialSearchToLinqService:   
Uses Sitecore's ContentSearchManager to provide a LINQ based implementation. Ordering not working and capped at 50 results due to Sitecore Query implementation stripping these additional parameters out.  

Search example: 

`var spatialResults = this._searchService.GetSpatialResultsByDistance(new Location(lat, longitude), radius, maxResults);`

## Customisation
To learn how to change:
* Index Name
* Field Names
* Indexed Templates

Please see [Settings](./03-Settings-and-Customisations)