# SIRI REST Client

**SiriRestClient** is an open-source reference implementation Android library for interacting with the RESTful SIRI (Service Interface for Real Time Information) interface for real-time transit data, such as that currently being used by the [MTA Bus Time API] (http://bustime.mta.info/wiki/Developers/SIRIIntro).  See the [SiriRestClientUI project](https://github.com/CUTR-at-USF/SiriRestClientUI/wiki) for an example of how to use this library in an Android app.

SIRI is a public transportation standard developed by the European standards organization CEN.  More information about SIRI can be found at the main [SIRI website](http://www.kizoom.com/standards/siri/).

All SiriRestClient source code is licensed under [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).

## Getting Started

### Using this library in an Android app

To add this library to your project using Maven, add the following to your pom.xml file:
~~~
<dependencies>
  <!-- SIRI POJOs -->
  <dependency>
      <groupId>edu.usf.cutr.siri</groupId>    
      <artifactId>onebusaway-siri-api-v13-pojos</artifactId>    
      <version>1.0.0</version>
  </dependency>
    
  <!-- SiriRestClient library -->
  <dependency>
      <groupId>edu.usf.cutr.siri</groupId>
      <artifactId>sirirestclient</artifactId>
      <version>1.0.0-SNAPSHOT</version>            
  </dependency>
</dependencies>

<!-- CUTR SNAPSHOTs/RELEASES -->
<repositories>
    <repository>
        <id>cutr-snapshots</id>
        <url>https://github.com/CUTR-at-USF/cutr-mvn-repo/raw/master/snapshots</url>
    </repository>        
    <repository>
        <id>cutr-releases</id>
        <url>https://github.com/CUTR-at-USF/cutr-mvn-repo/raw/master/releases</url>
    </repository>  
</repositories>
~~~

See the [SiriRestClientUI project](https://github.com/CUTR-at-USF/SiriRestClientUI/wiki) for an example of how to use this library in an Android app.

## Compiling the code yourself

### Setting up your environment

This project was created in [Eclipse](http://www.eclipse.org/downloads/) using the [Android SDK](http://developer.android.com/sdk/index.html) and [Android Plugin for Eclipse](http://developer.android.com/sdk/installing/installing-adt.html).  Libraries and dependencies are managed using [Maven] (http://eclipse.org/m2e/).  Note that you'll need to install the [m2e Android Maven plugin](http://rgladwell.github.com/m2e-android/) in Eclipse.

### Getting the code
To get started with this project, use a Git client to clone this repository to your local computer.  Then, in Eclipse do "File->Import->Maven->Existing Maven Projects", and point to the directory where you cloned the repo.

Next, you'll need to resolve a few dependencies on other projects, which is discussed in the next section below.

### Dependencies

##### *[Jackson JSON and XML Processor project](http://wiki.fasterxml.com/JacksonHome)*

SiriRestClient has dependencies on Jackson for parsing JSON and XML. XML parsing requires that you install additional modified XML library artifacts in your local Maven repository.  See the [Modifying XML libraries for Android](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for details.

Please see the [Parsing JSON and XML on Android wiki page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Parsing-JSON-and-XML-on-Android) for a full description of the use of Jackson with Android.

##### SIRI POJOs

This project also uses the [SIRI POJOs project](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos) for Jackson data binding.  This project is included in the Maven dependencies, so no action is required.

### Build the project

After you've completed the above steps, clean and build the project.  If you have any problems, try cleaning both projects, and restarting Eclipse, then building the SiriRestClient project.

### Deploying to your local Maven repository

If you've modified this project and want to install the resulting artifact in your local Maven respository, run the following at the command line:
~~~
mvn clean install
~~~

### CUTR Release Process

We've set up a repository to hold the artifacts from this project as a Gihub project - [cutr-mvn-repo](https://github.com/CUTR-at-USF/cutr-mvn-repo).

At CUTR, we should run the following at the command-line to create a new artifact:
~~~
mvn -DaltDeploymentRepository=cutr-snapshots::default::file:"/Git Projects/cutr-mvn-repo/snapshots" clean deploy
~~~

Then commit using Git and push new artifacts to Github.

Note that the "snapshots" in the command-line should be replaced with "releases" for release versions.

## Regenerating the client SIRI API code

We anticipate that the SIRI specification will change over time and the SIRI Plain Old Java Objects (POJOs) code will need to be regenerated.  The SIRI v1.3 POJOs are maintained in their own [OBA SIRI v1.3 POJOs project](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos).  If a new version of SIRI is released (e.g., v2.0), a new SIRI POJOs project will need to be created for this version of SIRI.

There are two strategies for creating new SIRI POJOs needed for data binding with a new version of SIRI:

1.  Use tools such as [json gen] (http://jsongen.byingtondesign.com/) to generate POJOs based on SIRI JSON data

2.  Strip the XML annotations and other characteristics that are incompatible with Android from [the SIRI JAXB classes](https://github.com/OneBusAway/onebusaway-siri-api-v13/) to create true POJOs that work on Android.  See the [current SIRI POJO project wiki](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos/wiki) for details on how to perform this manual process.

## Tutorials

We've developed several tutorials based on what we've learned implementing the SiriRestClient, especially in the area of JSON and XML parsing on Android:
* [Parsing JSON and XML on Android](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Parsing-JSON-and-XML-on-Android) - Discusses how to use Jackson data binding to parse JSON and XML data in an Android app
* [Modifying XML libraries for Android](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) - Discusses the challenges of using XML parsing libraries on Android and how to overcome them