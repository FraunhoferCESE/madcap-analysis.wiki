The MADCAP web-application will have the following features. This list is in progress and will be expanded steadily with new features:

1. **Secure handling of data**: The application handles data with great security. This includes full securing of the backend through the integration of OAuth, making the web-application usable for white-listed users only. Moreover, an internal user management handles which parts of the HTML and JavaScript code are seeable for specific users in the browser debugger by assigning permissions a user need to have to see a specific code-fragment. Confidential JavaScript files are only fetched from the backend once the user logged in as white-listed user. HTTP calls are automatically converted to HTTPS-calls to improve security even further.

2. **Presentation of location data on a map**: Location data for a specific day and user can be requested through the backend and gets shown on a Google Maps. Every location is shown as a separate marker on the map. Alternatively, the data can also be shown as a heatmap–layer instead of markers. The user can freely switch between both forms of presentation.

3. **Presentation of various data on a timeline**: Data for a specific day and user is loaded through the backend and shown on a timeline. The data can either represent the users used apps or his kind of movement (walking, driving a car, etc.) throughout the day.

4. **Dynamic generation of a filtered view**: Through a slider the user can create a specific view from the loaded data, showing only the data of the time window he stated. Data gets filtered out of the view completely or modified if it resides partially in the specified time window.

5. **Requesting of U.S. Census data**: On request the web-application can request and show U.S. data regarding one or a batch of coordinates. This includes demographic as well a geographic data. The smallest input unit the U.S. Census API handles are block groups. Therefore, writing an own extension of the API was necessary to handle census blocks as input unit.

6. **Caching of loaded data**: To miminize the calls to the backend, Loaded data sets are cached in the web-application and reused whenever possible. The size of the cache is variable and currently set to five. Event though only locaton data can be cached currently, the final web-application will support caching of all loaded data.

7. **Exporting data as CSV file**: data from the map view can be exported as a csv file. In the exported file, the entries are grouped by the census block they reside in. Every block entry includes the U.S. census data about this block as well as the time window calculated through the provided timestamps for the entries in the block.
