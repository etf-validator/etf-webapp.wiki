# Test project developer manual
This manual is intended for test developers seeking information on the basic development, maintenance and deployment of ETF test projects.

## Properties
A test project can possess several properties that are used internally, as meta data or as test run parameters.

The etf model recognizes the following meta data:

- etf.Author
- etf.LastEditor
- etf.CreationDate
- etf.LastUpdateDate
- etf.Version
- etf.Description
- etf.TestDomain

The _etf.TestDomain_ Parameter can be used to group test projects in the _test project overview_ or for filtering test projects by appending __testdomain__ to the HTTP GET query in the _test project overview_:


![testdomain_1](/uploads/610d65b2bd922ae0535097d7b9be7ec8/testdomain_1.png)

![testdomain_2](/uploads/0ab184806b68b6a5c1650458ffa5d08e/testdomain_2.png)

Once the ETF-WebApp user accesses the _test project overview_ with the _testdomain_ query parameter, a session cookie is set in the users web browser which will also filter test reports in the _test reports overview_ that were created with test projects in that test domain. An empty value can be used (?testdomain) to reset the session cookie and the filter mechanism.

To hide and ignore internally used parameters or the meta data, the parameter __etf.ignore.properties__ can be used, which accepts a list of names, separated with a comma. The selected parameters will then be hidden in the _test start configuration view_ and in the _test project overview_.

## Test project properties file
The parameters can be added in the test projects or outside the test projects with a property configuration file. The file uses the standard java property syntax _key = value_. The file must be placed parallel to the test project file with exactly the same project name and the extension __.etftp.properties__. Example:

```file
projects/
 sui/
  WebService-Tests-soapui-project.xml
  WebService-Tests.etftp.properties
 bsx/
  HugeFile-Test-basex.xq
  HugeFile-Test.etftp.properties
```

The file can be edited while the ETF-Webapp is running and the test project will be reloaded after about 1 Minute.

## Test project input parameters
The ETF-Webapp will pass in addition to the user specified parameters, test project dependent default parameters to the test drivers which execute the test project. The default parameters are not shown/configurable __directly__ by the User in the ETF-Webapp but indirectly determined by the ETF-Webapp, for instance a parameter for the full path to the project directory.

### SoapUI test project default input parameters
The _SuiTD_ test driver will pass the following parameters:

- etf.serviceEndpoint the web service endpoint, specified in the _test object view_ or in the _simplified configuration view_
- username the username used for HTTP basic authentication, specified in the _test object view_ or in the _simplified test run configuration view_
- password the password used for HTTP basic authentication, specified in the _test object view_ or in the _simplified test run configuration view_

### BaseX test project default input parameters
The _BsxTD_ test driver will pass the following parameters:

- projDir the full path to the project directory
- outputFile the full path to the XML output file, which the ETF will parse after the test run finished
- dbBaseName the BaseX database name
- dbCount number of database chunks. The BaseX test driver will split huge data into 30 GB chunks.
- dbDir full path to the database directory
- reportLabel the report label that is expected in the output XML report
- reportId the report UUID that is expected in the output XML report
- testObjectId the test object UUID that is expected in the output XML report
- validationErrors errors about not well-formed XML files which could not be imported into the test database. If a schema.xsd file exists in the test project directory, the variable will also contain the validation results.

### BaseX test project user input parameters check file
To check the the user input parameters for a BaseX test project, an input parameter check file can be created which will be started automatically before the test run. Only if the check file execution is successful the main test project file be executed. A BaseX check file has the ending __-bsxpc.xq__.

Example content of a user input check file:

```xquery
declare variable $User_Input_Parameter_Height external := "0";

try { let $x := xs:int($User_Input_Parameter_Height)
return if ($x<0)
then error($paramerror,concat("Parameter User_Input_Parameter_Height is a negative integer: '",data($User_Input_Parameter_Height),"'&#xa;"))
else ()
} catch * {
error($paramerror,concat("Parameter User_Input_Parameter_Height is not a positive integer: '",data($User_Input_Parameter_Height),"'&#xa;"))
},
```

## Developing a Schematron based test project

To create a test project for the tests implemented in a specific schematron file:

1. Copy the contents of the schematron test project template (available in the [bsx-ae repository on GitHub](https://github.com/interactive-instruments/etf-bsx-ae) - direct link is [this](https://github.com/interactive-instruments/etf-bsx-ae/tree/master/src/main/resources/testprojects/templates/schematron)) into a local folder (e.g. 'etf_myspecificschematron_project').
  * ETF test projects must have unique names.
2. Edit the file "Schematron.etftp.properties" and update the values of the properties "etf.TestDomain" and "etf.Author", as explained above.
  * Multiple test projects can share the same test domain. An author is defined for the test project but it can be the same in multiple projects.
3. Replace "schematron.sch" with the specific schematron file for the new test project. The file must be named "schematron.sch".
4. Load the test project into your ETF installation as explained in the [administration manual](admin_manual).
  * NOTE: a Schematron based test project is an XML data based test project and thus must be installed into 'projects/bsx'

## Modules
* [GmlGeoX Module](testproject_dev_modules_gmlgeox)