Use this page if your familar with setting up Helix based solutions.  A good starting point would be to have at lease setup [habitat](https://github.com/Sitecore/Habitat) before.

1. Install a fresh website of Sitecore 8.2.5 with SIM.  (WFFM is not required)
2. Checkout this repository (for example to: C:\Projects\Spatial)
3. Locate the file C:\Projects\Spatial\src\Foundation\Spatial\Code\App_Config\ConnectionStrings.config.transform.example
*  Copy and rename to ConnectionStrings.config.transform
*  From your Azure Console obtain your apiKey and service URL and update the file ConnectionStrings.config.transform to include these. 
3. Open the cmd prompt and navigate to the repository folder from step 2.
4. Run "npm install"
5. Run "gulp"
