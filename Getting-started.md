
_binjr_ is Java application, built on top of JavaFX, and requires a Java Runtime Environement version 1.8 with JavaFX version 8u40 or later.

Using the latest available version is highly recommended, as JavaFX is still an area where bug fixes and performance improvements are routinely provided with each new version.

The latest release can be found [here](https://github.com/fthevenet/binjr/releases/latest) 

You can either build it from source using Maven after cloning the repository, or download `binjr.jar`.

All dependencies are packaged inside the executable jar, so in order to start the application simply run: `java -jar binj.jar` (or double-click the jar file, provided your environment is configured adequately).

### Important Notice:

_**binjr relies on JavaFX for its user interface and WILL NOT START if is not present.**_

As of version 8, JavaFX is distributed by default in Oracle's JRE on all supported platforms. Unfortunately, it is not the case with the OpenJDK runtime environement provided by most Linux distributions.

In this case, you can either:
* Install the Oracle JRE for your platform.
* Build or installed a prebuilt package for [OpenJFX](http://openjdk.java.net/projects/openjfx/).

For instance, if you're running Ubuntu 16.04, OpenJFX can be installed via:

`sudo apt-get install openjfx`
