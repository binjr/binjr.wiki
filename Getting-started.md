#### Download an application bundle

Packages that contain all the dependencies required to run the app, including a copy of the Java runtime specially 
crafted to only include the required components and save disk space, are available on the [release page](https://github.com/binjr/binjr/releases/latest).  
The bundles are less than 45 MB in size and there is one for each of the supported platform: Windows, Linux and macOS.

Simply download the one for your system, unpack it and run `binjr` to start!

#### Launch the latest version via Apache Maven
 
Alternatively, if your environment is properly set up to run Java 11 and Apache Maven, you can start the latest
 published version of ***binjr*** by simply running the following command line:

* On Linux or macOS:  
  ```
  mvn exec:java -f <(curl https://binjr.eu/run-binjr.pom)
  ```
  
* On Windows: 
  ```
  curl https://binjr.eu/run-binjr.pom > %temp%\run-binjr.pom & mvn exec:java -f %temp%\run-binjr.pom  
  ```
  
> If you want to run a specific version, add the following to the mvn command; `-Dbinjr.version=X.X.X`. For instance, if you want to run version 2.3.0:
>   ```
>   mvn exec:java -Dbinjr.version=2.3.0 -f  mvn exec:java -f <(curl https://binjr.eu/run-binjr.pom)
>   ```
  
In that case, you do not need to worry about keeping your copy of ***binjr*** up to date: you will always be served with 
the latest version that was published over on [Maven Central](https://search.maven.org/search?q=g:%22eu.binjr%22).  
Downloaded components are cached local by Maven , so that it need to download them again every time you 
wish to run the application.

Please remember that in order to run ***binjr*** that way, you not only need to have Apache Maven installed on your 
machine but also need your JAVA_HOME environment variable pointing at a copy of a __Java runtime version 11 or later__.

#### Build from source

You can also build or run the application from the source code using the included Gradle wrapper. Simply clone the [repo from Github](https://github.com/binjr/binjr/) and run:
* `./gradlew build` to build the JAR for the all the modules.
* `./gradlew run` to build and start the application straight away.
* `./gradlew clean packageDistribution` to build an application bundle for the platform on which you ran the build.





