# SIRI REST Client

This project is an open-source reference implementation Android app for interacting with the RESTful SIRI (Service Interface for Real Time Information) interface, such as that currently being used by the [MTA Bus Time API] (
http://bustime.mta.info/wiki/Developers/SIRIIntro)

SIRI is a public transportation standard developed by the European standards organization CEN.  More information about SIRI can be found at the main [SIRI website.] (http://www.kizoom.com/standards/siri/)

For more information about this project, please see the [project homepage.](http://www.nctr.usf.edu/2012/03/moving-america-on-transit-innovation-in-real-time-transit-information/)

### To import project

This project was created in Eclipse using the Android SDK and Android Plugin for Eclipse.  Libraries and dependencies are managed using [Maven] (http://maven.apache.org/).

To get started with this project, use a Git client to clone this repository to your local computer.  Then, in Eclipse browse to the working directory and select "Import Maven projects".  When you first build the project, Maven should download the remote dependencies. 

The [ActionBarSherlock (ABS)](http://actionbarsherlock.com/) integration, which adds support for the Android ActionBar to pre-3.0 devices, is not managed through Maven due to compatibility issues with Maven, Eclipse, and Android.  We include the source for ABS in a subdirectory of this project (SiriRestClient\ActionBarSherlock), so you just need to import this project into Eclipse as an existing Android project (File->Import->Android->Existing Android Code Into Workspace).  Then, clean and build both projects.  If you have any problems, try cleaning both projects, and restarting Eclipse, then building the ABS project, then the SiriRestClient project.

Several libraries related to [the Jackson project XML parser](https://github.com/FasterXML/jackson-dataformat-xml) are included in the "libs" directory  instead of being managed through Maven due to issues with XML parsing on Android (see the [Dependencies page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/JSON-and-XML-Parsing-Dependencies) for details).

### Dependencies

SiriRestClient has dependencies on [the Jackson project](http://wiki.fasterxml.com/JacksonHome) for parsing JSON and XML.  Please see the [Dependencies page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/JSON-and-XML-Parsing-Dependencies) for a full description of the use of Jackson with Android.

### Adding your own developer key for SIRI REST API servers

Since the MTA BusTime API requires a [developer key] (http://bustime.mta.info/wiki/Developers/Index) to submit requests, you need to add your own developer key.  When you compile and execute the app, your key will automatically be pulled from this file and populated in the key field.

First, create a folder `raw` in your project under the `res` directory, and then create a plain text file in the `raw` folder named `devkey.txt`.  Then, add ONLY your developer key to this file WITHOUT any whitespace or other characters.  

As a result of the above steps, you should have a plain text file containing your developer key at `/res/raw/devkey.txt`.

### To regenerate the client SIRI API code

We anticipate that the SIRI specification will change over time and new client code will need to be regenerated.  We are currently using the [JSON Gen](http://jsongen.byingtondesign.com/index.jsp) tool to regenerate the client code based on a server JSON response.