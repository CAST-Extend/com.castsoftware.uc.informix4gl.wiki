Welcome to the com.castsoftware.uc.informix4gl wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Informix 4GL** language. This does not include the server part, that should be analyzed with another mean, usually the standard SQL Analyzer.

# In what situation should you install this extension?
When your application is built with Informix 4GL language and you want to compute transactions and/or use Enlighten for knowledge discovery activities.

# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

# Informix 4GL versions compatibility

This extension is compatible with following versions of Informix 4GL :

| Informix 4GL version   | Supported | Comment |
| -----------------------|:---------:|:--------|
| all versions          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |


# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.32, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK, the objects and links being created in extensions points analysis level and application level.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select `INFORMIX4GL` language as well as root of source files.
Note: on CMS, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, for `SQL` language, and targeting the folder containing the .sql files (DDL).   

Add the following lines in the code-scanner-config.xml file and restart Console services.

    <discoverer extensionId="com.castsoftware.uc.informix4gl" dmtId="fourglfilediscoverer"

                fileExtensions=".4gl;.per;.4GL;.PER;" label="Fourgl Files"/>


<TODO: add a screen-shot of CMS for AU creation>

For Client/Server links, no configuration is required, since the SQL Analyzer will parse the client-side SQL Named Query' SQL statement, and create the appropriate links to server objects (table, views, procedures).   


# Operation instructions

## List of file extensions for source code delivery
| file extension | Description                             | 
| ---------------|:----------------------------------------|
| .4gl           | Program definition, main and functions  |
| .per           | Screen definition                       |
| .4db           | This XML format is not supported for Database structure delivery. Use DDL within a .sql file instead, for SQL ANalyzer |

## Source preparation and analysis configuration instructions
none. Informix 4GL source files will be analyzed where they live.


## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save Informix 4GL objects in the Analysis Service.
  * This task produces a log file, important to check.         
  * The extension implements also the end_application() extension point : it will log some messages in the global End application log, sample name is  ApplicationExtensions-20210311-131233.castlog    .


     

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected        


Sample ApplicationExtensions-xxxxxxxx.castlog with correct execution:     
 2021-03-11 13:17:22,816 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.uc.informix4gl...    
 2021-03-11 13:17:22,818 	INFO	MODULMSG ; Body	Done running plugin com.castsoftware.uc.informix4gl.       
 

* Check Analysis Unit content
  * Check at least that the number of Informix 4GL Program is equal with the DMT package content (number of .4gl files)
  * Check that you have a decent number of Informix 4GL Function if you have the program sour file declare functions.
In case of mismatch, there is likely a parsing error.
    
Sample AU content:

<add a screen-shot of CMS for AU content>


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| rid         | icon     | Custom/Standard object type    | 
| ------------|:--------:|:-------------------------------|
| 9           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLProgram.ICO" alt="Program" width="32" height="32">         | INFORMIX4GL_Program            |
| 8           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLMain.ico" alt="Main" width="32" height="32">         | INFORMIX4GL_Main               |
| 5           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLFunction.ico" alt="Function" width="32" height="32">| INFORMIX4GL_Function           |
| 6           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLMenu.ICO" alt="Menu" width="32" height="32">| INFORMIX4GL_Menu               |
| 7           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLScreen.ICO" alt="Screen" width="32" height="32">| INFORMIX4GL_Screen             |
| 10          |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLGlobals.ICO" alt="Globals" width="32" height="32">| INFORMIX4GL_Globals            |
| N/A         |   ![SQL Named Query](https://github.com/CAST-Extend/com.castsoftware.uc.informix4gl/blob/master/SQLNamedQuery.png)       | CAST_SQL_NamedQuery created for each SQL statement identified |



## List of links between custom objects
| link type       | Caller type           | Callee type          | Comment                                              | 
| ----------------|:----------------------|:---------------------|:-----------------------------------------------------|
| callPerformlink | INFORMIX4GL_Program   | INFORMIX4GL_Program  |                                                      |
| calllink        | INFORMIX4GL_Function  | INFORMIX4GL_Function |                                                      |
| includelink     | INFORMIX4GL_Program   | INFORMIX4GL_Globals  |                                                      |

## Sample graphical view in Enlighten

![Graphical view of Informix 4GL + SQL Analyzer analysis](https://github.com/CAST-Extend/com.castsoftware.uc.informix4gl/blob/master/Informix4GL_GV.png?raw=true)


No specific quality rules will be visible in CAST Dashboards for the current version.     
However, the set of SQL common rules will be enabled thanks to the creation of SQL Named queries.     



# Known issues

- callLinks are not created when the called function is defined and implemented in a separate source file from the caller.    
This is the case of a construct where foo_main.4gl is calling functions in foo.4gl.   This pattern is maybe due to Genero Studio (IDE that generates I4GL code).   


# Limitations and potential enhancements

- Add links to and from SCREEN (forms) to the Program or Function using it. See sample 3 at [4GL on Wikipedia](https://fr.wikipedia.org/wiki/4GL)   
- Screen : Manage the [TABLES] tag in .per files.   
- Add links to and from Menu objects.   
- Add quality rules from existing Informix 4GL development best practices and cross-technologies best practices  
- Add technical sizes, for each object type, for display in CED or HD.   
- Clean LanguagePattern XML in order to avoid Warnings from UA engine.   
- Compute CC with MAv2.   
- Create log messages for analysis level and application level logs to set AIA expectations.    
- Study other file extensions (*.4db, *.4pw, *.4pwcfg, *.4pwdb, ...)    
- Detect and Report Warning if a SQL query is built with a dynamic approach that would make its resolution out of reach.     
- Replace with open(file.get_path(), 'r') as f: with open_source_file() which autotdetects encoding.   (Is it available at analysis level ?)   

<a name="rn"></a>
# Release Notes
## Version 1.0.11
Extension is compatible with AIP Console.