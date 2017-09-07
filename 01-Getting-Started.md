# Settings

This project assumes the following settings:

Source location: C:\projects\spatial\
Website location: C:\websites\sc82u5.dev.local\
Website URL: http://sc85u5.dev.local/

Setup is based on the habitat sample project. So please head on over to: 
[01 Getting Started ](https://github.com/Sitecore/Habitat/wiki/01-Getting-Started) on the habitat github repo.

# Prerequisites
* This helix project is configured with Sitecore 8.2.5
* It does not require WFFM (as compared to the habitat example site)
All other resources are [as per habitat resources guide.](https://github.com/Sitecore/Habitat/wiki/02-Resources)

# Searching

`List<SpatialSearchResultItem> GetSpatialResultsByDistance(Geocoding.Location coordinate, double searchRadius, int maxResults = 50);`

        public JsonResult GetMapPoints(double lat, double longitude, double radius, int maxResults = 50)
        {
            IIndexConfiguration indexConfig = new IndexConfiguration();
            IDistanceCalculatorService distanceCalculator = new DistanceCalculatorService();
            ISpatialSearchService spatialSearch = new SpatialSearchService(indexConfig, distanceCalculator);
            var results = spatialSearch.GetSpatialResultsByDistance(new Location(lat, longitude), radius, maxResults);
            return this.Json(results);
        }