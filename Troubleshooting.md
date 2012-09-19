Having problems?  See if we have a solution.

## Known Issues

### Problem parsing XML

This usually comes from the fact that we're using a hack to get around Android's dislike of including javax.xml.* classes in our app.  This is especially tricky with Jackson v2.1 is in pre-release, since we depend on the SNAPSHOTs from the Sonatype repository (we need Jackson v2.1 since SIRI XML uses an "unwrapped" list format, which isn't supported in Jackson before v2.1).

If you have problems with XML parsing, make sure you have the most recent snapshots from ALL the below projects.

Managed via Maven pom.xml:
* jackson-core - should come directly from Sonatype repository via pom.xml configuration
* jackson-databind - should come directly from Sonatype repository via pom.xml configuration
* jackson-annotations - should come directly from Sonatype repository via pom.xml configuration

Require manual configuration, JARs are put in Android app "libs" directory:
* jackson-dataformat-xml - grab the [JAR from Sonatype repository](https://oss.sonatype.org/content/repositories/snapshots/com/fasterxml/jackson/dataformat/), but you need to modify it using JarJar.  See [this page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for instructions.  Then, put the JAR in your project "libs" directory.
* aalto-xml - should come from aalto project, but you need to modify it using JarJar.  See [this page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for instructions.  Then, put the JAR in your project "libs" directory.
* stax-api - should come from stax API project, but you need to modify it using JarJar.  See [this page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for instructions.  Then, put the JAR in your project "libs" directory.
* stax2-api - should come from stax2 API project, but you need to modify it using JarJar.  See [this page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for instructions.  Then, put the JAR in your project "libs" directory.
* woodstox-core-asl - should come from woodstox project, but you need to modify it using JarJar.  See [this page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/Modifying-XML-libraries-for-Android) for instructions.  Then, put the JAR in your project "libs" directory.