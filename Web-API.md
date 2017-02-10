**Since: ETF-Webapp Version 2.0.0**

The ETF Web API v2 is used to retrieve Framework metadata, start/observe/manage tests and retrieve test results.

The API is published as swagger definition on [Swaggerhub](https://app.swaggerhub.com/api/etf/etf/). The ETF web application instance also provides the Swagger web interface which is available at

```
http://your-etf-server/swagger-ui.html
```

Simple example for retrieving all installed Executable Test Suites:
```
http://your-etf-server/v2/ExecutablteTestSuites.json
```
Please see the Swaggerhub definition for more information.

Please note that ETF version 2 is not released yet and therefore the v2 API may slightly change until the final release.