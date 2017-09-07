Instructions for installing the Sitecore Package. 

## # [v1.0](https://github.com/Aceik/Sitecore-Azure-Search-Spatial/blob/master/lib/Package/Sitecore%20Azure%20Search%20Geo%20Spatial-v1.0.zip)   (Compatible with Sitecore 8.2) 
- Switch on Azure Search Configs.  [Instructions Here.](./04-Turn-on-the-Azure-Search-Configs)
- Add a new connection string for Azure Search into the connectionstrings.config  [Instructions Here.](./03-Settings-and-Customisations)
- Install the package. 
- Rebuild all the indexes via the control panel.  
- Verify indexes are visible in Azure Portal.

### Installation Testing
If you would like to test out the Spatial Search try the following steps:
1. Create a new template (For example: `/sitecore/templates/Project/Common/Content Types/Office`)
2. In the new template make it inherit from:
* /sitecore/templates/Foundation/Spatial/_hasCoordinate
* /sitecore/templates/Foundation/Spatial/_hasPlaceName
3. Create some new Sitecore items based on your new template under `/sitecore/content/Home`
* Enter a Lat, Long and PlaceName for each
* Try this website for Lat Long lookup: http://www.latlong.net/
4. Edit the Home item presentation details (/sitecore/content/Home)  and add the rendering called "Spatial Results Test" to the placeholder "page-body".  (_Ensure your Layout has this placeholder_)
5. Publish all items just created and updated. 
6. Load the homepage, you should see a list of the spatial items just created and there distances from QLD Australia. 
