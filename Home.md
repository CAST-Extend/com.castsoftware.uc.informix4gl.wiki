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

This extension is compatible with all AIP versions from 7.3.6 to 8.3.12, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK, the objects and links being created in extensions points analysis level and application level.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select Informix 4GL language as well as root of source files.

<add a screen-shot of CMS for AU creation>


# Operation instructions

## List of file extensions for source code delivery
| file extension | Description                             | 
| ---------------|:----------------------------------------|
| .4gl           | Program definition, main and functions  |
| .per           | Screen definition                       |

## Source preparation and analysis configuration instructions
none. Informix 4GL source files will be analyzed where they live.


## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save Informix 4GL objects in the Analysis Service.
  * This task produces a log file, important to check.            
     

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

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
| 8           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLMain.ICO" alt="Main" width="32" height="32">         | INFORMIX4GL_Main               |
| 5           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLFunction.ico" alt="Function" width="32" height="32">| INFORMIX4GL_Function           |
| 6           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLMenu.ico" alt="Menu" width="32" height="32">| INFORMIX4GL_Menu               |
| 7           | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLScreen.ico" alt="Screen" width="32" height="32">| INFORMIX4GL_Screen             |
| 10          |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.informix4gl/master/Configuration/Languages/INFORMIX4GL/res/INFORMIX4GLGlobals.ico" alt="Globals" width="32" height="32">| INFORMIX4GL_Globals            |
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

- none reported


# Limitations and potential enhancements

- Add links to and from SCREEN (forms) to the Program or Function using it. See sample 3 at [4GL on Wikipedia](https://fr.wikipedia.org/wiki/4GL)
- Add quality rules from existing Informix 4GL development best practices and cross-technologies best practices
- Add technical sizes, for each object type, for display in CED or HD.

