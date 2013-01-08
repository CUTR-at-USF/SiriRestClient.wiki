This page contains the results of performance benchmarking for parsing JSON and XML on Android using Jackson.

## Methodology

### Normal benchmark

This type of benchmark is used to test different configuration options such as JSON vs. XML response times, WiFi wireless link vs. cell network response times, or using the Jackson internal HTTP connection object vs. the Android HttpURLConnection object.

1. Install the SiriRestClientUI from the APK (i.e., not installed via Eclipse deploy process).  No obfuscation is used in the current app version.
2. Connect your device to computer with Android DDMS running so you can view Logcat output.
3. Start the app
4. Set appropriate settings for the test via the 'Settings" menu item (e.g., Parsing XML vs. JSON, internal vs. Android HTTP connection, number of consecutive tests, time between tests, beep on test complete, etc.)
5. Browse to the "Stop_Request" tab in the app.
6. Use the following parameters, and then press the 'Submit" button:
  * key=add-your-key-here
  * OperatorRef=MTA
  * MonitoringRef=308214
  * StopMonitoringDetailLevel=normal
  * MaximumNumberOfCallsOnwards=1
7. Check the LogCat output.  When the tests are complete, you should see a comma-delimited list of elapsed response times in the log.  Click on this, and copy and paste this into a new .CSV file that you create.  You'll need to remove the beginning timestamp and info from the log, as well as the trailing bracket.  For example, you'll paste the following text - `01-08 12:18:17.133: D/SiriRestClientUI(7957): [472.485884, 4981.10789, 5076.606135, 5520.280787, 5355.745459, 5243.094766, 5109.629177, 5228.170304, 6932.275292, 5249.198839, 4993.987486, 5397.466809, 5602.258507, 5281.977721, 7573.355714, 6665.862963, 6040.622616, 5530.230429, 5260.857622, 5797.375249]` - but you should change it so its just the comma-delimited times, such as `472.485884, 4981.10789, 5076.606135, 5520.280787, 5355.745459, 5243.094766, 5109.629177, 5228.170304, 6932.275292, 5249.198839, 4993.987486, 5397.466809, 5602.258507, 5281.977721, 7573.355714, 6665.862963, 6040.622616, 5530.230429, 5260.857622, 5797.375249`.  Save this .CSV file with a name such as `test1.csv`.
8. Open the CSV file in Excel.  You should see the times each in their own column.  Copy these values, then open the main spreadsheet you're using to track elapsed response times and click on the top cell of the column you want to paste the values in.  Then, do `Paste->Paste Special` and check the `Transpose` option, and click Ok.  This will give you a column of the response times that you can use to create a graph or do other analysis.

Note that many Android devices will keep the app as a cached background process after the first request is executed (i.e., a cold start), even if the user closes the app.  Therefore, since the first request triggers the caching of objects used to parse the request, the first request will typically take longer than subsequent requests executed after the cold start (i.e., warm starts).  Android may kill the cached process if it runs low on memory or if the device is rebooted.  At this time, the app will revert to the cold start status and the first request that is executed once the app is started will again take much longer than subsequent warm starts.

### Benchmarking cold starts vs. cached Jackson objects

TODO - explain process of testing cold starts against cached Jackson objects