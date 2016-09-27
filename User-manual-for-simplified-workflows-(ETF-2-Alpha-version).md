This manual is intended for testers seeking information on the execution of tests.

## Starting tests
The landing view shows you the available executable test suites. The metadata of an executable test suite can be shown by clicking on the + plus button.

placeholder

Start a new test by clicking on the Start button.

placeholder

In the next view you have to provide information about the test object that will be tested. If you selected an executable test suite that is intended to test XML data, you have to upload your test data in a ZIP file (note: your test data will be deleted automatically from the server after the test run). In this example a XML file is tested. Upload the data by clicking on the "Choose File" button. Additional test run parameters will appear. The description of the parameters can be showed by hovering with the mouse over the Question mark sign. For this example the default parameters are used. Make sure you have entered the correct information of the test object. Start the test run by clicking on Start:

placeholder

A view will be opened where the test run can be monitored. The test start and the whole test run may take a while. The results will be directly shown when the test run ends.

Note: if necessary the test run can be canceled with the Cancel button.

placeholder

## Test report view

The test results are summarized hierarchically in a report. At the top level there are the test suites.

placeholder

By clicking on one test suite all test cases in that test suite are shown. Failures in a test suite can be immediately recognized by the red warning symbol, the number of failed test cases is shown in the right corner.

placeholder

A test step may consist of multiple assertions. Assertions stand for atomar test queries on the lowest level. Red colored assertions have been failed.

placeholder

By clicking on the assertions the expected result of a test query, the test result and the associated requirements, from which the assertion has been derived, are shown.

placeholder

To show more information "All details" can be selected in the drop-down menu.

placeholder

Afterwards additional details like the test query are shown.

placeholder

## Test report overview

By clicking on the back arrow button in the top left corner, all last test reports are shown (also reports from test runs of other users).

placeholder

In this view the report can be opened again by clicking on **Open report** or can be downloaded by clicking on the **Download** button. The log file of the test run can be opened with the **Open log** button. By clicking on **Delete report** button, the report will be deleted.



