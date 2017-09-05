Use this page if your familar with setting up Helix based solutions.  A good starting point would be to have at least setup [habitat](https://github.com/Sitecore/Habitat) before.

1. Install a fresh website of Sitecore 8.2.5 with SIM.  (WFFM is not required)
2. Checkout this repository (for example to: C:\Projects\Spatial)
3. Locate the file C:\Projects\Spatial\src\Foundation\Spatial\Code\App_Config\ConnectionStrings.config.transform.example
*  Copy and rename to ConnectionStrings.config.transform
*  From your Azure Console obtain your apiKey and service URL and update the file ConnectionStrings.config.transform to include these. 
4. Open and build the project in Visual Studio 
5. Open the cmd prompt and navigate to the repository folder (solution folder) from step 2.
4. Run "npm install"
5. Run "gulp Z-Search-Disable-Lucene-Configs"  (If it fails the first time, run it through a 2nd time)
5. Run "gulp Z-Search-Enable-Azure-Configs"
5. Run "gulp"
* Gulp will now build the project and copy all the files required over the top of the Vanilla install you just setup with SIM.
* Unicorn will also run at the end of the "default" gulp task. 
6. Login into the Sitecore CMS backend.
7. Publish the entire site.
8. Rebuild the indexes. As per ![Picture](https://drive.google.com/a/aceik.com.au/file/d/0Bwdd7ZyO3yJySUVzb2M0cWh6THc/view?usp=sharing)



***

If you get an error at the end saying** > Error: stdout maxBuffer exceeded** 
The best thing to do is navigate to the unicorn console.
http://sc82u5.dev.local/unicorn.aspx

Sync all the projects in the console.

