# Settings

Firstly make sure you have disabled the Lucene configurations and enabled the Azure configs.

## Index Field Name
If you wish to change the name of the field that stores you geo-coordinates (GeoJson) can be changed in the files:
Foundation.CloudSpatialSearch.config

- Update the setting 
`<sc.variable name="GeoJsonPrefix" value="geo_" />`
This prefix will control which fields are considered to be EDM.GeographyPoint by the spatial search index.
- `<sc.variable name="GeoJsonFieldName" value="location" />`
Your indexed EDM.GeographyPoint field will be constructed with the Prefix + this setting = "geo_location"
- Locate the file SpatialSearchResultItem.cs and change the `[JsonProperty("geo_location")]`  for deserialisation.

## Index Name
If you wish to change the name of the new index. 
- Update Foundation.CloudSpatialSearch.Master.Index.config  or Foundation.CloudSpatialSearch.Web.Index.config
- Change the ID attribute index node.  `<index id="$(developerName)master_geo_index"`
- As this is a cloud index you may want each developer connecting to the index to have a different index name. In this case set new variable `<sc.variable name="developerName" value="developer_" />` in the file Foundation.CloudSpatialSearch.config
- Also change the file Aceik.Foundation.CloudSpatialSearch.IndexRead.Searching.IndexConfiguration.cs
 `public string IndexName => Sitecore.Configuration.Settings.GetSetting("developerName") + "{0}_geo_index";`

## Connection Strings
You will need to obtain your Azure Search Index URL and the api key to connect. 
Update the file connectionstrings.config
`  <add name="cloud.search"`
  	`connectionString="serviceUrl=https://YOURPREFIX.search.windows.net;apiVersion=2015-02-28-Preview;apiKey=YOURKEY"/>`

## Search Crawler
- You can update the root Sitecore path if your site has a different structure.  Look in the files
- Update Foundation.CloudSpatialSearch.Master.Index.config  or Foundation.CloudSpatialSearch.Web.Index.config
    `<Root>/sitecore/content/Home</Root>`

- If your installing this via the Sitecore package you will want to update the template filter. 
- This restricts indexing to only the templates specified. 
- Update the file Foundation.CloudSpatialSearch.config
- Look for `<include hint="list:AddIncludedTemplate">`
- Add your template or change the current entry to match the template your items will be based on. 
- `<Office>{1FE24C92-7A2E-47B9-840F-293DFC53D917}</Office>`

- Currently the spatial index is not searching all fields.
- You can specify additional fields under the node
- `<include hint="list:AddIncludedField">`

## Spatial Template Items
- The template your Sitecore items are based on should inherit from:
1. /sitecore/templates/Foundation/Spatial/_hasCoordinate
2. /sitecore/templates/Foundation/Spatial/_hasPlaceName

If you wish to use other templates, simply update the code in Aceik.Foundation.CloudSpatialSearch.IndexWrite.Computed.GeoLocationField to use the coordinate fields you require.
- `var lat = sitecoreIndexable.Item.Fields[Templates.Office.Fields.Latitude].Value;`
- `var longitude = sitecoreIndexable.Item.Fields[Templates.Office.Fields.Longitude].Value;`










