## Getting started

There are several ways to get up and running with ***binjr***:

### Download an application bundle

The simplest way to start using ***binjr*** is to download an application bundle from the [release page](https://github.com/binjr/binjr/releases/latest).  

These bundles contain all the dependencies required to run the app, including a copy of the Java runtime specially 
crafted to only include the required components and save disk space.  
They are less than 45 MB in size and there is one for each of the supported platform: Windows, Linux and macOS.

Simply download the one for your system, unpack it and run `binjr` to start!

### Launch the latest version via Apache Maven
 
Alternatively, if your environment is properly set up to run Java 11 and Apache Maven, you can start ***binjr*** simply by running the following command line:

#### On Linux or macOS:

* To start the latest version:
  ```
  mvn exec:java -f <(curl https://binjr.eu/run-binjr.pom)
  ```
* To start a specific version:
  ```
  mvn exec:java -f <(curl https://binjr.eu/run-binjr.pom) -Dbinjr.version=2.3.0
  ```
  
#### On Windows:

* To start the latest version:
  ```
  curl https://binjr.eu/run-binjr.pom > %temp%\run-binjr.pom & mvn exec:java -f %temp%\run-binjr.pom  
  ```
* To start a specific version:
  ```
  curl https://binjr.eu/run-binjr.pom > %temp%\run-binjr.pom & mvn exec:java -f %temp%\run-binjr.pom -Dbinjr.version=2.3.0
  ```
  
Runnning ***binjr*** that way means that you don't need to worry about keeping your copy up to date: it will always start 
the latest version that was published over on [Maven Central](https://search.maven.org/search?q=g:%22eu.binjr%22) 
(unless you explicitly set the desired version, see above).   
Downloaded components are cached locally by Maven, so it doesn't need to download them again every time you 
run the application.

> **NB:** In order to run ***binjr*** that way, you not only need to have Apache Maven installed on your 
> machine but also need your JAVA_HOME environment variable to point at a copy of a __Java runtime version 11 or later__.

### Build from source

You can also build or run the application from the source code using the included Gradle wrapper.  
Simply clone the [repo from Github](https://github.com/binjr/binjr/) and run:
* `./gradlew build` to build the JAR for the all the modules.
* `./gradlew run` to build and start the application straight away.
* `./gradlew clean packageDistribution` to build an application bundle for the platform on which you ran the build.