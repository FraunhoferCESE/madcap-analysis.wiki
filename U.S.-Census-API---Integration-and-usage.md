# CitySDK
  
CitySDK is a tool provided by the U.S. census to query census data from their servers.  
  
**Setup**  
CitySDK needs own as well as external libraries to work as intended. Below you see the CDNs this project uses to run citySDK:  
* https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.1/jquery.js  
* https://www.promisejs.org/polyfills/promise-6.1.0.js  
* https://cdn-geoweb.s3.amazonaws.com/terraformer/1.0.5/terraformer.min.js  
* https://cdn-geoweb.s3.amazonaws.com/terraformer-arcgis-parser/1.0.4/terraformer-arcgis-parser.min.js  
* https://cdn.rawgit.com/uscensusbureau/citysdk/gh-pages/static/js/citysdk/core/citysdk.js  
* https://cdn.rawgit.com/uscensusbureau/citysdk/gh-pages/static/js/citysdk/modules/census.citysdk.js  
  
**First code**  
Before we start to query data, we need to setup citySDK in our application. The following code needs to be executed before calling querying-methods:  
`var censusModule = new CensusModule(KEY);`  
A key must be requested as instructed on the official citySDK website.  

**Aliases used**
[Aliases](https://uscensusbureau.github.io/citysdk/developers/aliases/)
"api": "sf1" decenial list
"api":"acs5" american community survey