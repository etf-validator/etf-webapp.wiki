This installation guide is intended for Administrators/Developers who install the ETF Web application 2 beta on Windows 7 in a Tomcat 8 application server.

The ETF Web application version 2 beta is not intended for production environments.

## Prerequisites:
* Machine with at least 4 GB Ram (8GB are recommended, 16 GB and more if a large set of XML files are tested)
* Java 8 is installed
* Tomcat 8 installed and configured


## Configure Tomcat
Tomcat 8 must be run with UTF-8 file encoding. The configuration depends on how Tomcat is started on Windows. Accordingly, one of the two following chapters applies.

### Tomcat is started as service
If the Tomcat is running as a service on Windows, the parameters must be set in the service configuration (each parameter must be on a new line):

![tomcat_service](https://cloud.githubusercontent.com/assets/13570741/24648926/97582bd6-1925-11e7-966c-a18337c56756.png)
```bash
-Dfile.encoding=UTF-8
-Djavax.servlet.request.encoding=UTF-8
```
See the [Tomcat Howto](https://tomcat.apache.org/tomcat-8.0-doc/windows-service-howto.html) for more information.

### Tomcat is started in batch mode

If the Tomcat is started on Windows on the console via the batch file catalina.bat, the file setenv.bat must be created in the subfolder bin, of the Tomcat installation directory, with the following content:

```bash
set JAVA_OPTS=-Dfile.encoding=UTF-8 -Djavax.servlet.request.encoding=UTF-8
```

## ETF installation steps:

1. Download the [latest ETF-Webapp](https://services.interactive-instruments.de/etfdev-af/etf-public-dev/de/interactive_instruments/etf/etf-webapp/2.0.0/etf-webapp-2.0.0.war) version, using etf-public-dev as user and password.
2. Rename the etf-webapp-2.x.x.war file to etf-webapp.war . Otherwise, the version must be specified in the URL after the deployment.
3. Either copy the etf-webapp.war file to *TOMCAT_INSTALLATION_DIRECTORY\webapps* **OR** deploy the file using the Tomcat manager. If the manager is used, make sure that **max-file-size** and **max-request-size** are set to at least 157286400 (150 Megabytes) in the *TOMCAT_INSTALLATION_DIRECTORY\webapps\manager\WEB-INF\web.xml* file:
```xml
    <multipart-config>
      <!-- 150MB max -->
      <max-file-size>157286400</max-file-size>
      <max-request-size>157286400</max-request-size>
      <file-size-threshold>0</file-size-threshold>
    </multipart-config>
```
4. The application will start and initially create the ETF directory structure in the directory %ALLUSERSPROFILE% (default: C:\ProgramData). If the environment variables TOMCAT_HOME or CATALINA_HOME are set the etf.log file is stored in *TOMCAT or CATALINA_HOME\logs\etf.log* otherwise in *%ALLUSERSPROFILE%\etf\logs\etf.log*
5. Download the [latest GmlGeoX library](https://services.interactive-instruments.de/etfdev-af/etf-public-dev/de/interactive_instruments/etf/bsxm/etf-gmlgeox/1.1.0/etf-gmlgeox-1.1.0.jar). Rename the downloaded file to GmlGeoX.jar (note that the file name is case-sensitive!). Afterwards copy the file to *%ALLUSERSPROFILE%\de\interactive_instruments\etf\bsxm*. You may need to restart the ETF Web application.
6. Download [Executable Test Suites](https://github.com/interactive-instruments/etf-webapp/wiki/Executable-Test-Suite-repositories) and extract archives into the %ALLUSERSPROFILE%\etf\projects directory. The web application will automatically load the Executable Test Suites after a few seconds.
7. The web application can be accessed via [http://localhost:8080/etf-webapp](http://localhost:8080/etf-webapp)