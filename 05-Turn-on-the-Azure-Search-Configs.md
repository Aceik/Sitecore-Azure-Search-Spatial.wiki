In the gulp file we have included 2 x scripts that will allow you to switch from lucene based search indexes to Azure Search based indexes. 

This gulp script was built as a result of instructions on this [Sitecore page] (https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/search_and_indexing/configure_azure_search)

This assumes you have a running Sitecore instance already. 

1. Make sure the the instanceRoot is setup in the gulp-config.js file located in the root of this repo.
`var instanceRoot = "C:\\Websites\\sc82u5.dev.local";`
2. Run `npm install` from the root of the checked out repository.  (You will need node installed) 
3. Run 'gulp Z-Search-Disable-Lucene-Configs'   ** Run it again if you get an error the first time around.
4. Run 'gulp Z-Search-Enable-Azure-Configs'
5. Rebuild your indexes and check the Azure console to see if you have indexes.