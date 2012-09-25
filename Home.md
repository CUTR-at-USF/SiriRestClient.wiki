# SIRI REST Client

**Siri REST Client** is an open-source reference implementation Android mobile app for interacting with the RESTful SIRI (Service Interface for Real Time Information) interface for real-time transit data, such as that currently being used by the [MTA Bus Time API] (http://bustime.mta.info/wiki/Developers/SIRIIntro).

SIRI is a public transportation standard developed by the European standards organization CEN.  More information about SIRI can be found at the main [SIRI website](http://www.kizoom.com/standards/siri/).

All Siri REST Client source code is licensed under [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).

## Getting Started

<img src="https://github.com/CUTR-at-USF/SiriRestClient/wiki/SIRI_App_-_Veh_request_device.png" width="382" height="664" align=right title="SirRestClient Screenshot"/>

### Setting up your environment

This project was created in [Eclipse](http://www.eclipse.org/downloads/) using the [Android SDK](http://developer.android.com/sdk/index.html) and [Android Plugin for Eclipse](http://developer.android.com/sdk/installing/installing-adt.html).  Libraries and dependencies are managed using [Maven] (http://eclipse.org/m2e/) (with a few exceptions for ActionBarSherlock, Jackson XML libraries, and the OneBusAway SIRI POJOs, as discussed below).

### Getting the code
To get started with this project, use a Git client to clone this repository to your local computer.  Then, in Eclipse do "File->Import->Maven->Existing Maven Projects", and point to the directory where you cloned the repo.

You'll also need the [SIRI POJOs project](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos) for Jackson data binding.  Clone this project using Git as well, and then add this as a dependency in your SiriRestClient app via "Properties->Java Build Path->Projects->Add..".

Note that for the project to build successfully, you'll need to provide a developer API key in a text file.  Please see the below section "Adding your own developer key for SIRI REST API servers" for instructions to do this.

Next, you'll need to resolve a few dependencies on other projects, which is discussed in the next section below.

### Dependencies

#### *[ActionBarSherlock (ABS)](http://actionbarsherlock.com/)*

We use ABS to add support for the Android ActionBar to pre-Android 3.0 devices.  ABS dependencies are not managed through Maven due to compatibility issues with Maven, Eclipse, and Android.  We include the source for ABS in a subdirectory of this project ([SiriRestClient\ActionBarSherlock](https://github.com/CUTR-at-USF/SiriRestClient/tree/master/ActionBarSherlock)), so if you cloned the main SiriRestClient you already have this code as well.  

You just need to import the ActionBarSherlock project into Eclipse as an existing Android project (File->Import->Android->Existing Android Code Into Workspace) for SiriRestClient to see it.

#### *[Jackson JSON and XML Processor project](http://wiki.fasterxml.com/JacksonHome)*

SiriRestClient has dependencies on Jackson for parsing JSON and XML. Some dependencies for this are included in the "libs" folder of the project, and some are managed via Maven.  No configuration should be required for these dependencies to build with the SiriRestClient.   

Please see the [Parsing JSON and XML on Android wiki page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Parsing-JSON-and-XML-on-Android) for a full description of the use of Jackson with Android.

### Build the project

After you've completed the above steps, clean and build both projects (ActionBarSherlock and SiriRestClient, in that order).  If you have any problems, try cleaning both projects, and restarting Eclipse, then building the ABS project, then the SiriRestClient project.

## Modifying the project

### Adding your own developer key for SIRI REST API servers

Since the MTA BusTime API requires a [developer key] (http://bustime.mta.info/wiki/Developers/Index) to submit requests, you need to add your own developer key.  When you compile and execute the app, your key will automatically be pulled from this file and populated in the key field.

First, create a folder `raw` in your project under the `res` directory, and then create a plain text file in the `raw` folder named `devkey.txt`.  Then, add ONLY your developer key to this file WITHOUT any whitespace or other characters.  

As a result of the above steps, you should have a plain text file containing your developer key at `/res/raw/devkey.txt`.

### To regenerate the client SIRI API code

We anticipate that the SIRI specification will change over time and the SIRI Plain Old Java Objects (POJOs) code will need to be regenerated.  The SiriRestClient mobile app currently supports SIRI v1.3 via the [OBA SIRI v1.3 POJOs project](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos).

There are two strategies for creating new SIRI POJOs needed for data binding with a new version of SIRI:

1.  Use tools such as [json gen] (http://jsongen.byingtondesign.com/) to generate POJOs based on SIRI JSON data

2.  Strip the XML annotations and other characteristics that are incompatible with Android from [the SIRI JAXB classes](https://github.com/OneBusAway/onebusaway-siri-api-v13/) to create true POJOs that work on Android.  See the [current SIRI POJO project wiki](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos/wiki) for details on how to perform this manual process.

## Tutorials

We've developed several tutorials based on what we've learned implementing the SiriRestClient, especially in the area of JSON and XML parsing on Android:
* [Parsing JSON and XML on Android](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Parsing-JSON-and-XML-on-Android) - Discusses how to use Jackson data binding to parse JSON and XML data in an Android app
* [Modifying XML libraries for Android](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) - Discusses the challenges of using XML parsing libraries on Android and how to overcome them