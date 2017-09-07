This page assumes that you [have already installed the Sitecore Package.](05-Installing-Sitecore-Package)

## Usage
1. Create a new template that inherits from the following templates 
* /sitecore/templates/Foundation/Spatial/_hasCoordinate
* /sitecore/templates/Foundation/Spatial/_hasPlaceName

2. Create a number Sitecore items (buckets if more than 100) that will contain searchable co-ordinates. 
* Update the file /App_Config/Include/Foundation/Foundation.CloudSpatialSearch.config to include the ID of your new template. 
`<include hint="list:AddIncludedTemplate">`
* In the same file include any other fields you would like indexed under:
`<include hint="list:AddIncludedField">`

## Usage

## Customisation
To learn how to change:
* Index Name
* Field Names
* Indexed Templates
Please see [Settings](./03-Settings-and-Customisations)