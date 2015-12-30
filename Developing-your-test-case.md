In this page is described how to create your custom test case into Crystal.

# Where to save it

The only constraint to follow, if you want to develop your own test case, is to save it into the `<crystal>/TestCases` path into separate sub-folder. Feel free to choose your preferred name.
Only `JMeterLogs` as name of the folder is not admitted because it will be used by the automatic report extraction of all the test cases.

# Mandatory report plugin

For each test case, you can develop all the reports you may require. The only constraint requested from Crystal is that one report should be defined with the settings described below.

- At least one report for each test case must be created. Feel free to choose type and name. If you don't have specific needs, a Simple Data Writer is recommended.

- Configure the report with the XML format ('Save As XML' flag) or CSV format. In both cases with all possibile flags selected.

- The filename must be defined as described below:

`${__BeanShell(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator,)}..${__BeanShell(File.separator,)}JMeterLogs${__BeanShell(File.separator,)}${__TestPlanName}_${__time(yyyy-MM-dd_HH-mm-ss,)}_${__UUID}.xml`

This string will instruct JMeter to save the log report into the `<Crystal>/TestCases/JMeterLogs` folder with the name `<ScriptName>_<date/time>_<UUID>.xml` (or `csv`).