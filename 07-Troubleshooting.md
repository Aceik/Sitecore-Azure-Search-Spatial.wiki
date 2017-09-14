**Question**: I just tried installing the package, and I got an error.  In the log it says:
Could not find configuration node: contentSearch/indexConfigurations/defaultLuceneIndexConfiguration

**Answer**:  Make sure all the Azure configs are enabled and all the Lucene configs are disabled inside the App_Config folder. 


***


**Question** Now when I try to open the Content Editor I get the error: [InvalidOperationException: Index has not been initialized.]
   Sitecore.ContentSearch.Azure.CloudSearchProviderIndex.EnsureInitialized() +76

**Answer** Make sure you have added Azure Search to the connectionstring.config file.


***


**Question** I'm getting a js error on the map: Google Maps API error: MissingKeyMapError

**Answer** Open up \sc82u5.dev.local\Website\Scripts\Maps\maps.js  and on line 42 add in the Google Maps API key.  You will need to generate this with your google account. 

https://developers.google.com/maps/documentation/javascript/get-api-key

`fileref.setAttribute("src", "https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=MapModule.initMaps");`
