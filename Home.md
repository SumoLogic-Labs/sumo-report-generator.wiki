# SumoLogic Report Generator
This tool allows a user to execute multiple searches, and compile the data in a single report. Currently, the only format is Excel (.xlsx). Each tab in Excel would correspond to a search executed in Sumo Logic.

##Usage
To use the tool, simply run from your command line:
```
$java -jar sumo-report-generator.jar

usage: SumoLogic Report Generator
 -c,--config <arg>   Path to the report JSON configuration file.
 -d,--debug          Enable debug logging.
 -h,--help           Prints help information.
 -t,--trace          Enable trace logging.
 -v,--version        Get the version of the utility.
```

##JSON Configuration File

To generate a report, simply configure  JSON configuration file that defines the report.  Here is a basic example:
```json
{
  "username" : "<username/accessid>",
  "password" : "<password/accesskey>",
  "url" : "https://api.sumologic.com/api/v1",
  "destinationFile" : "/some/path/workbook.xlsx",
  "reportSheets" : [
    {
      "sheetName" : "errors",
      "searchJob" : {
        "query": "error | count",
        "from": "2015-09-20T00:00:00",
        "to": "2015-09-20T23:59:59",
        "timezone": "PST"
      }
    }
  ]
}
```
Your username/password can be using your SumoLogic credentials, or an accessId/accessKey.  The URL you choose should be the URL based on your deployment.  You can define any number of report sheets, each reportSheet represents a sheet in the final Excel Workbook.  The sheetName will be the name of the sheet.  Note that standard limitations of naming sheets in Excel apply. The searchJob is the Sumo search you want to execute and populate in the sheet.  Make sure you properly escape your query as you would with any SumoLogic API call.

##Advanced Features
###Property Replacement
If you have a template JSON file that you wish to reuse that contains 10 queries.  Updating certain things for every query can be tedious.  Enter propertyReplacements.  This feature allows you to define a set of key/value pairs.  You can then reference the key in any SearchJob you define.  OMUS will replace that key with the value before executing the Search Job.  This means if you have a template with 10 queries, instead of replacing the from/to date (for example) 20 times, you just do it 2x.  Here is the same example above, using property replacements for the from/to date.
```json
{
  "username" : "<username/accessid>",
  "password" : "<password/accesskey>",
  "url" : "https://api.sumologic.com/api/v1",
  "destinationFile" : "/some/path/workbook.xlsx",
  "propertyReplacementConfig" : {
    "propertyReplacements" : [
      {
        "replacementKey" : "from_date",
        "replacementValue" : "2015-09-20T00:00:00"
      },
      {
        "replacementKey" : "to_date",
        "replacementValue" : "2015-09-20T23:59:59"
      }
    ]
  },
  "reportSheets" : [
    {
      "sheetName" : "errors",
      "searchJob" : {
        "query": "error | count",
        "from": "2015-09-20T00:00:00",
        "to": "2015-09-20T23:59:59",
        "timezone": "PST"
      }
    }
  ]
}
```
###Workbook Templates
OMUS does not formatting at the moment.  However, there may be situations where you run the same set of SearchJobs and possibly add columns with formulas, and change the spacing of columns, or add conditional formatting.  OMUS supports using pre defined workbook templates by simply adding the path to the template into your JSON configuration.
```json
{
  "username" : "<username/accessid>",
  "password" : "<password/accesskey>",
  "url" : "https://api.sumologic.com/api/v1",
  "destinationFile" : "/some/path/workbook.xlsx",
  "templateFile" : "/some/path/workbook_template.xlsx",
  "propertyReplacementConfig" : {
    "propertyReplacements" : [
      {
        "replacementKey" : "from_date",
        "replacementValue" : "2015-09-20T00:00:00"
      },
      {
        "replacementKey" : "to_date",
        "replacementValue" : "2015-09-20T23:59:59"
      }
    ]
  },
  "reportSheets" : [
    {
      "sheetName" : "errors",
      "searchJob" : {
        "query": "error | count",
        "from": "2015-09-20T00:00:00",
        "to": "2015-09-20T23:59:59",
        "timezone": "PST"
      }
    }
  ]
}
```
The template can add columns, formulas, conditional formatting or change the column/row width and it will be respected when the workbook is generated.  This can save you time by eliminating your need to format the excel workbook.  Note that added columns are not touched, so formulas will not be replicated down to the number of rows contained in a sheet.  In order to ensure the data from your search is correctly populated, you must ensure the column names in your template correspond to the column names in your searches.  If you forget a column in the template and it exists in your search, it will be ommitted.  

##Limitations

* Requires Java 1.8!
* Only .xlsx format is supported currently
* The results are simply output to excel manual formatting may be required if you do not use a template.
* Any search you execute is executed against the SumoLogic Search Job API, therefore, any limitations of the API apply to this tool.
