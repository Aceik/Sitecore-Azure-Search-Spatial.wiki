Instructions for installing the Sitecore Package. 

Please note you don't need to install the Sitecore packages if you are building the source Helix solution.  The packages just provide another means to setup on an environment.

## # [v1.0](https://github.com/Aceik/Sitecore-Azure-Search-Spatial/blob/master/lib/Package/Sitecore%20Azure%20Search%20Geo%20Spatial-v1.0.zip)   (Compatible with Sitecore 8.2 Update 1 and later) 
- Switch on Azure Search Configs.  [Read More](./05-Turn-on-the-Azure-Search-Configs)
- Add a new connection string for Azure Search into the connectionstrings.config  [Instructions Here.](./04-Settings-and-Customisations)
- Install the package. 
- Rebuild the indexes ending with "geo_index" via the control panel.  
- Verify indexes are visible in Azure Portal.

### Installation with [Demo package](https://github.com/Aceik/Sitecore-Azure-Search-Spatial/blob/master/lib/Package/Sitecore-Azure-Search-Spatial%20Installation%20Demo-v1.0.zip)
If you would like to test out the Spatial Search try the following steps:
1) Install Sitecore instance with SIM.
2) Add the Azure Search Connection string
3) Turn on Azure Search index configs and turn off lucene
4) Install package "Sitecore Azure Search Geo Spatial-v1.0.zip"
5) Install package "Sitecore-Azure-Search-Spatial  Installation Demo-v1.0.zip"

**Please note that Azure Search Configs must be turned on an Lucene configs turned off before installing the demo package.**  [Read More](./05-Turn-on-the-Azure-Search-Configs)

6) Publish Entire Site
7) Rebuild Indexes the indexes "web_geo_index" and "master_geo_index"
8) Test out the homepage