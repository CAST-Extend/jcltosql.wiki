[DEPRECATED]   - This is now supported in AIP - Welcome to the com.castsoftware.labs.jcl.to.sql wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension provides automated configuration for JCL to SQL Object link creation.

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application contains JCL's accessing DB2 for z/OS database.
The following pattern is supported:    
- DB2 DDL's are delivered, and SQL Analyzer is used to analyse the DDL.

Use Cases of Extension:
- Function Point Counting

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.11 and 8.3.4, and will be also in future versions.
It relies on Extension SDK.    
Furthermore, it has been tested with:    
- CAST AIP 8.3.7  
- SQL Analyzer v3.0.0-alpha1    

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal SQL Analyzer analysis for the SQL part.    
Perform a normal Mainframe analysis for the JCL part.    

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (Mainframe Analysis + SQL Analyzer) + any other analysis unit, the Extension point End Application is launched.     
There, the com.castsoftware.labs.jcl.to.sql extension will link JCL Step objects and SQL Analyzer Table / View objects used in JCL.
<a name="checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
Mainframe analyzer log : responsible to create the JCL step objects     
SQL Analyzer : responsible to create the Table and View objects      
Application Extension log : responsible to create the links. This log is stored in LISA folder.

How to detect JCL to DB2 potential Links?
1. grep JCL files for IBM utilities : DSNTIAUL, INZUTILB etc...
2. Check Manually a few sysin areas in order to detect patterns used to access database.
SELECT
DELETE
UPDATE
INSERT

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| useSelectlink        | JCL Step  | Table or View   |  Select Link if query contains Select DML  |
| useInsertlink        | JCL Step  | Table or View   |  Insert Link if query contains Insert DML  |
| useDeletelink        | JCL Step  | Table or View   |  Delete Link if query contains Delete DML  |
| useUpdatelink        | JCL Step  | Table or View   |  Update Link if query contains Update DML  |


<a name="graphical"></a>
## Sample graphical view in Enlighten
![JCL DB2 Table](https://github.com/CAST-Extend/jcltosql/blob/master/jcltosql.JPG)


<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- Call procedure

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version
## Version 1.0.1 Release Notes
* Added a info statement
## Version 1.0.2 Release Notes
* Fixed a small bug
## Version 1.0.3 Release Notes
* updated sql parser file