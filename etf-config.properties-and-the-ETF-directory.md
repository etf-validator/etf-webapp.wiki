**Since: ETF-Webapp Version 2.0.0**

The deployment directory, in which the ETF web app is deployed by the web application server, can not be used to store data because it is also deleted, when the ETF web application is undeployed. Therefore a separate ETF data directory is used.

### The application determines the ETF data directory in the following order:
1. If the environment variable `ETF_WEBAPP_PROPERTIES_FILE` or the java property `etf.webapp.properties.file` is set, the file will be used to configure the etf directory.
2. If on _Linux_ a `/etc/etf/etf-config.properties` file exists, the file will be used to configure the etf data directory.
3. If an etf-config.properties file exists in the 'etf' subfolder of the root filesystems ('/etf' on Linux, 'C:/etf', 'D:/etf', etc. on Windows), the file will be used to configure the etf directory.
4. If a etf-config.properties file exists in the home subfolder '~/.etf' (note that the directory is hidden) on _Linux_, or in the 'etf' subfolder of the 'My Documents folder' (%DEFAULTUSERPROFILE%) on _Windows_, the file will be used to configure the etf directory.
5. If on _Windows_ the etf-config.properties file exists in the ProgramData folder ( %ALLUSERSPROFILE% ), the file will be used to configure the etf directory.
6. If the etf-config.properties file is not found, a template configuration and the default ETF data directory structure will be created in the home subfolder 'etf' on Linux and in the ProgramData folder ( %ALLUSERSPROFILE% ) on Windows.

The configuration file may contain relative paths, starting in the directory of the configuration file.

The used configuration file and directories are logged as information messages in the etf.log file -which is also stored in the ETF data directory- but the messages are also written to the standard output.