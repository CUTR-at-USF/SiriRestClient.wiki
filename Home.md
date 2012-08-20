# SIRI REST Client

This project is an open-source reference implementation Android app for interacting with the RESTful SIRI (Service Interface for Real Time Information) interface, such as that currently being used by the [MTA Bus Time API] (
http://bustime.mta.info/wiki/Developers/SIRIIntro)

SIRI is a public transportation standard developed by the European standards organization CEN.  More information about SIRI can be found at the main [SIRI website.] (http://www.kizoom.com/standards/siri/)

For more information about this project, please see the [project homepage.](http://www.nctr.usf.edu/2012/03/moving-america-on-transit-innovation-in-real-time-transit-information/)

## To import project

This project was created in Eclipse using the Android SDK and Android Plugin for Eclipse.  Libraries and dependencies are managed using [Maven.] (http://maven.apache.org/)

To get started with this project, use a Git client to clone this repository to your local computer.  Then, in Eclipse browse to the working directory and select "Import Maven projects".  When you first build the project, Maven should download most of the dependencies.  

The [ActionBarSherlock (ABS)](http://actionbarsherlock.com/) integration, which adds support for the Android ActionBar to pre-3.0 devices, is not managed through Maven due to compatibility issues with Maven and Eclipse.  You'll need to download the ABS zip file from the [ABS download site](http://actionbarsherlock.com/download.html), and then in Eclipse go to "New->Other->Android->Android Project from Existing Code" to import the "library" folder of the ABS library project.  Then, right click on the SiriRestClient project in Eclipse and go to "Properties".  Click on the "Android" node in the left column, and scroll down to the bottom of the page until you see the "Library" section.  Remove any existing broken references, then click on "Add", and add the ABS library project you just imported, and click on "Apply".  You many also need to click on the "Java Build Path" node in the left column, click on the "Projects" tab, and if the ABA project doesn't appear in that window click "Add..." and add your ABS project to the build path.  Finally, on the "Order and Export" tab make sure that the box next to the ABS project is checked.  Click Ok, and this should add ABS as a dependency in your project.

Since the MTA BusTime API requires a [developer key] (http://bustime.mta.info/wiki/Developers/Index) to submit requests, you can add your key to the file /res/raw/devkey.txt.  When you compile and execute the app, your key will automatically be pulled from this file and populated in the key field.

## To regenerate the client SIRI API code

We anticipate that the SIRI specification will change over time and new client code will need to be regenerated.  We are currently using the [JSON Gen](http://jsongen.byingtondesign.com/index.jsp) tool to regenerate the client code based on a server JSON response.