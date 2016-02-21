###Foreword

Subproject MazdaRoutesManager is designed for editing and managing routes and destinations stored in your SD card and Opera browser in your Mazda.

You can:
* run it locally with runSpringBoot.bat (you need Java7 at least and Maven)
* use deployed version at https://mazdaroutesmanager.appspot.com/

Mazda-enhanced-compass-routing is able to upload all its stored routes to this app and the app will send them to your predefined email. You do not have to use https://mazdaroutesmanager.appspot.com/, but you can run the app on your own and expose to the internet :)

###How to begin

First you need to obtain a GraphHopper API key, which will be used to calculate routes in the editor and in Opera browser in your Mazda. So please vist https://graphhopper.com/ and sign up for free. Then in the API key tab add new key.

If you have the API key go back to the Mazda Routes Manager and click at red warning label (right on the navbar) and enter it in the promt dialog. At the end press "Create settings.js", which will create settings file for you. Save it into your SD card into system/js folder.

###How to edit routes
First load your settings.js file (Upload file -> Choose file -> Load settings). Now you are able to right click on the map and set start and finish of your route. The application will use the GraphHopper API key to calculate the route. Once the route is calculates press New route -> Add to list.
Once you are happy with the routes you have, press "Save to file" and download the zip file. Unzip it and place the content into your SD card into system/js folder.