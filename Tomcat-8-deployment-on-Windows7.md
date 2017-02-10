This installation guide is intended for Administrators/Developers who install the ETF Web application preview version 2 on Windows 7 in a Tomcat 8 application server.

The ETF Web application preview version 2 is not intended for production environments.

Prerequisites:
* Machine with at least 1 GB Ram (8GB are recommended)
* Java 8 is installed
* Tomcat 8 installed and configured
* Tomcat 8 is started with UTF-8 file encoding:
```bash
JAVA_OPTS="-Dfile.encoding=ISO-8859-1"
```

Installation steps:

1. Download the [latest ETF-Webapp](https://services.interactive-instruments.de/etfdev-af/etf-public-dev/de/interactive_instruments/etf/etf-webapp/2.0.0/etf-webapp-2.0.0.war) version, using etf-public-dev as user and password.
2. Either copy the etf-webapp.war file to *TOMCAT_INSTALLATION_DIRECTORY\webapps* **OR** deploy the file using the Tomcat manager. If the manager is used, make sure that **max-file-size** and **max-request-size** are set to at least 157286400 (150 Megabytes) in the *TOMCAT_INSTALLATION_DIRECTORY\webapps\manager\WEB-INF\web.xml* file:
```xml
    <multipart-config>
      <!-- 150MB max -->
      <max-file-size>157286400</max-file-size>
      <max-request-size>157286400</max-request-size>
      <file-size-threshold>0</file-size-threshold>
    </multipart-config>
```
3. The application will start and initially create the ETF directory structure in the directory %ALLUSERSPROFILE% (default: C:\ProgramData). If the environment variables TOMCAT_HOME or CATALINA_HOME are set the etf.log file is stored in **TOMCAT/CATALINA_HOME***\logs\etf.log* otherwise in *%ALLUSERSPROFILE%\etf\logs\etf.log*
4. Download [Executable Test Suites](Executable Test Suite repositories) and extract archives into the %ALLUSERSPROFILE%\etf\projects directory. The web application will automatically load the Executable Test Suites after a few seconds.
5. The web application can be accessed via [http://localhost:8080/etf-webapp](http://localhost:8080/etf-webapp)