# Searching

Example from within a controller action: 

        public JsonResult GetMapPoints(double lat, double longitude, double radius, int maxResults = 50)
        {
            IIndexConfiguration indexConfig = new IndexConfiguration();
            IDistanceCalculatorService distanceCalculator = new DistanceCalculatorService();
            ISpatialSearchService spatialSearch = new SpatialSearchService(indexConfig, distanceCalculator);
            var results = spatialSearch.GetSpatialResultsByDistance(new Location(lat, longitude), radius, maxResults);
            return this.Json(results);
        }

_Ideally IIndexConfiguration, IDistanceCalculatorService and ISpatialSearchService are injected using a DI container._

Key Search method:

    var results = spatialSearch.GetSpatialResultsByDistance(new Location(lat, longitude), radius, maxResults);

# Helix Settings

This project assumes the following settings:

Source location: C:\projects\spatial\
Website location: C:\websites\sc82u5.dev.local\
Website URL: http://sc85u5.dev.local/

Setup is based on the habitat sample project. So please head on over to: 
[01 Getting Started ](https://github.com/Sitecore/Habitat/wiki/01-Getting-Started) on the habitat github repo.

# Helix Prerequisites
* This helix project is configured with Sitecore 8.2.5
* It does not require WFFM (as compared to the habitat example site)
All other resources are [as per habitat resources guide.](https://github.com/Sitecore/Habitat/wiki/02-Resources)

# Sitecore Package Prerequisites
* Sitecore 8.2 Update 1 (The initial release does not include the Azure Configs)
* Azure Search Index Provider enabled. 

