# How to Build the App
The following software should be installed before attempting to build the `dividend-reformulater` app:

* [Git](https://git-scm.com/downloads)
* A build of OpenJDK 17 or higher, such as [Amazon Corretto 17](https://aws.amazon.com/corretto/)
* [LibreOffice](https://www.libreoffice.org/download/download-libreoffice/) (24.8.x recommended)
* [Apache Maven](https://maven.apache.org/)

If you do not want to install Git, you can [download a ZIP](https://github.com/serock/dividend-reformulater/archive/refs/heads/main.zip) of the source code instead.
However, using Git will make it easier to keep your copy of the source code up to date, via the `git pull` command.

## Download the Source Code
Use Git to download the source code:

```Shell
git clone https://github.com/serock/dividend-reformulater.git
```

## Build the App
Use Maven to build and package the app into a JAR file:

```Shell
cd dividend-reformulater
mvn clean package
```

If the build is successful, Maven displays the following message:

```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

and the `dividend-reformulater` JAR is in the `target` subdirectory.

## Create a Distributable Archive (optional)
A distributable archive is an archive file, like a `.zip` or `.tar.gz` file, that contains all of the JARs needed to run the app.
After a successful build, use Maven to create the archive:

```
mvn assembly:single
```

If Maven was successful, the archive is in the `target` subdirectory.

## Cross-Packaging
The instructions above assume that the app will be run on the same platform on which it was built.
It is possible to build the app to run on one platform while building it on a different platform.

Within the `pom.xml`, there are four profiles defined for cross-packaging:

* `for-debian` (LibreOffice is installed under `/usr/lib`, on Debian, Ubuntu, etc.)
* `for-linux` (LibreOffice is installed under `/usr/lib64`, on Fedora, openSUSE, etc.)
* `for-macos`
* `for-windows`

One of the four profiles should be added to the `mvn` commands.
For example, a distributable archive for Windows can be created on Linux with the following commands:

```
mvn -P for-windows clean package
mvn -P for-windows assembly:single
```

