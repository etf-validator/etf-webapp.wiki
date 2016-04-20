# Development manual 
This manual is intended for developers seeking information on the development of ETF components.

## Prerequisites

You need access to the interactive-instruments etf repository. If you didn't receive your credentials yet, request access by mailing to etf a+ interactive-instruments d0t de.

Additionally your development system has to fulfil the following requirements:
- JAVA JDK 1.8

**Please note**: gradle is used as build system, but you do not need to download and install it, because all etf modules use the built-in gradle wrapper script, which will automatically download and install the required gradle version.

## Gradle repository configuration
Gradle will download all required dependencies from the ii repository. 

To set the credentials create (if it does not exist) or edit the file `gradle.properties` which is located in the directory `.gradle`in you home directory (i.e. ~/.gradle/gradle.properties ).

```properties
ii.etfdev.repo.username=user@withMailadress.com
ii.etfdev.repo.password=password
```

## Local development

If you want to use your local changed etf libraries without uploading them to the ii repository, you have to modify the version.properties file of **every** local etf project and add **-SNAPSHOT** to the version property, i.e.:

```properties
version=1.0.1-SNAPSHOT
```

Then libraries can be installed to your local gradle repository and used by the other libraries by running the **install** gradle task.