# Helix Prerequisites
* This helix project is configured with Sitecore 8.2.5
* It does not require WFFM (as compared to the habitat example site)
All other resources are [as per habitat resources guide.](https://github.com/Sitecore/Habitat/wiki/02-Resources)

# Helix Settings

This project assumes the following settings:

Source location: C:\projects\spatial\
Website location: C:\websites\sc82u5.dev.local\
Website URL: http://sc85u5.dev.local/

Setup is based on the habitat sample project. So please head on over to: 
[01 Getting Started ](https://github.com/Sitecore/Habitat/wiki/01-Getting-Started) on the habitat github repo.



# Sitecore Package Prerequisites
* Sitecore 8.2
* Azure Search Index Provider enabled. 


# Setup Steps
Use this page if your familar with setting up Helix based solutions.  A good starting point would be to have at least setup [habitat](https://github.com/Sitecore/Habitat) before.

1. Install a fresh website of Sitecore 8.2.5 with SIM.  (WFFM is not required, Disable MongoDb)
2. Checkout this repository (for example to: C:\Projects\Spatial)
3. Locate the file C:\Projects\Spatial\src\Foundation\Spatial\Code\App_Config\ConnectionStrings.config.transform.example
*  Copy and rename to ConnectionStrings.config.transform
*  From your Azure Console obtain your apiKey and service URL and update the file ConnectionStrings.config.transform to include these. 
4. Open and build the project in Visual Studio 
5. Open the cmd prompt and navigate to the repository folder (solution folder) from step 2.
6. Run "npm install"
7. Run "gulp Z-Search-Disable-Lucene-Configs"  (If it fails the first time, run it through a 2nd time)
8. Run "gulp Z-Search-Enable-Azure-Configs"
9. Run "gulp"
* Gulp will now build the project and copy all the files required over the top of the Vanilla install you just setup with SIM.
* Unicorn will also run at the end of the "default" gulp task. 
10. Login into the Sitecore CMS backend.
11. Publish the entire site.
12. Rebuild the indexes from the control panel in the CMS.
13. You can now browse to the homepage and give the demo a try! 




***

If you get an error at the end saying** > Error: stdout maxBuffer exceeded** 
The best thing to do is navigate to the unicorn console.
http://sc82u5.dev.local/unicorn.aspx

Sync all the projects in the console.



