All projects have their own URL and can run at the same time. However, Maven will only upload to one project at the time. To change the project to upload to, conduct the following steps (Steps, which only have to be executed when switching to a brand new project are marked with (X)):

1. (X) Enable the Google Maps JavaScript API in the Google Cloud Console under API Manager>Library
1. (X) Create under API MAnager>Credentials an OAuth 2.0 client Id for a web application and and API key. Both should be restricted to only work from the URL of the project. The URL can be seen under App Engine>Version and choosing 'analysis' in the dropdown bar.
1. (X) Create a private String in the Constants class with the value of the OAuth 2.0 client Id. Write the API key into the corresponding comment in the index.html file. Since the keys only work with the web application (if step 2 was conducted properly), it is ok to have them public. Also create a variable with the value of the OAuth 2.0 client id at the beginning of the method auth() in initializing_file.js.
1. Change the value of WEB_CLIENT_ID in the Constants class to the OAuth 2.0 client id of the new project.
1. Change the value in 	\<script src="https://maps.google.com/maps/api/js?key=\<CHANGE HERE\>&libraries=visualization&v=3"\>\</script\> in index.html to the API key of the new class.
1. change the app.version and app.id in the pom.xml to the name and version of the new project. The name can be seen in App Engine>Version. Do the same in appengine-web.xml (Here, the fields are called application and version).
1. Change the client id at gapi.auth.authorize({client_id: <CHANGE HERE> ,scope: 'https://www.googleapis.com/auth/userinfo.email', immediate: true}, auth); to the client id of the new project.
1. (X) Create UserInformation Entities for all users in the datastore, which shall be able to use the web application. USe the same structure for the entity as in the other projects.
1. (X) Change the immediate-parameter from the line in the last step to true

The switching is now completed and maven will upload to the new project with the new project's credentials.

Last step (X): When "immediate" was changed to true in the last step, run the web application once and accept the permissions in the popup window. Check that Firefox and Chrome don't block the popup! Change "immediate" back to false and update the web application through Maven.
