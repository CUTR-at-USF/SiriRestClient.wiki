TODO - list dependencies here, including XML limitations with Android, instructions for modifying necessary JARs for XML to work with Jackson on Android.

## JSON

## XML

Several libraries related to [the Jackson project XML parser](https://github.com/FasterXML/jackson-dataformat-xml) are included in the "libs" directory  instead of being managed through Maven due to issues with XML parsing on Android (see the [Dependencies page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/JSON-and-XML-Parsing-Dependencies) for details).

### Libraries Required for XML parsing
* Aalto (StAX and StAX2-based parser used for XML parsing) - https://github.com/FasterXML/aalto-xml
* Woodstox (StAX implementation) - http://woodstox.codehaus.org/
* Jackson Dataformat XML (Jackson extension for XML parsing) - https://github.com/FasterXML/jackson-dataformat-xml
* @JsonAutoDetect (Jackson setting used to disable isGetters in POJOs so XML parsing will work) - see http://www.cowtowncoder.com/blog/archives/2011/02/entry_443.html for more info

### Tools required
* JarJar (used to convert XML parsing-related JARs to Android-compatible JARs) - http://code.google.com/p/jarjar/

## HTTP connection
* Android HttpURLConnection object - http://developer.android.com/reference/java/net/HttpURLConnection.html
* Comparison of Android's HTTP clients - http://android-developers.blogspot.com/2011/09/androids-http-clients.html

or use Jackson's internal HTTP connection