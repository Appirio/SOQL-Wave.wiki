# Introduction

Appirio’s SOQL utility is a browser based query analyzer that provides a set of niche features compared to SFDC workbench. This is one of the most popular asset & default tool used by Appirians in almost every project. 

Appirio’s SOQL Wave tool is built on top of above tool that enables user to upload Salesforce data to Analytics Cloud with few button clicks. This tool comes quite handy when you want to demo SFDC Wave within few min. You can upload up to   50 million records using this tool.

These are the features provided by SOQL Wave 
1. Enhanced SOQL tool.
2. Create JSON Metadata.
3. Data upload to Wave

Enhanced SOQL tool

These are the list of niche features provided by  SOQL wave compared to workbench.

➢	It lives right inside your org - so it's really quick & easy to get to. 
➢	The results appear in an HTML table, where you can easily cut & paste them. 
➢	ID fields show up as clickable links. 
➢	Joins are handled in a relational-type style - joined fields simply show up as additional columns, instead of as related/embedded objects. 
➢	You can see the raw query result if you want it (the result of the sforce.connection.query() call). 
➢	It supports SELECT * syntax. 
➢	It supports the DESC command. 
➢	It supports LIST OBJECTS to see a list of all sobjects. 
➢	You can get output in CSV format. 
Create JSON Metadata

Wave uses the JSON metadata uploaded to InsightExternalData to format/classify the raw data. SOQL Wave tool provides an UI based configuration to create these complex JSON behind the scene.

These are the highlights:

1.	Auto classify:

The column in the SOQL are auto classified based on the actual Salesforce field type.
➢	INTEGER/DOUBLE/CURRENCY → Numeric.
➢	DATE/DATETIME → Date.
➢	All others → Text
 


2.	Update field type format:

When the metadata gets generated it sets default format based on the dataType definition of the field.
➢	INTEGER → #
➢	DOUBLE → #.00
➢	Date → yyyy-MM-dd
➢	DATETIME → yyyy-MM-dd’T’HH:mm:ssZ
➢	CURRENCY → $#,###.00
 

3.	Change facts to dimension:

By default metadata detection classifies INTEGER/DOUBLE/CURRENCY dataTypes as Numeric. If the use case requires a specific field to be classified as dimension, then user can edit the data type from Numeric to Text. The same applies for the datatype "Date"
 


4.	Multi New/Edit:

The tool provides user-friendly option to create/update multiple metadata at the same time.
 








5.	Rename Dimension:

By default, column names used in the SOQL query will be used as field name in dataset. We can easily change the display name by editing the metadata before upload.
 
Upload Data to Wave

These are the features available with this tool
1.	Upload data to Wave.

When you are satisfied with the SOQL analysis, click the “Create Dataset” button. This will initiate a background process to split the resulset to small batches and upload them to InsightExtenalDataPart.
 







2.	Data upload status.
This tool also displays the upload status when a huge dataset is uploaded to Wave.
 

Installation
	Login to SFDC wave org. Copy the unmanaged url for this tool in the browser and hit enter. Follow the installation instruction.
Accessing the tool
	Open the Datasets tab from All Tabs menu.

 
	
Common Installation error:
These are the common problems while installing this unmanaged package.
1.	Tab limit:
The tool create Dataset tab by default. If your org has more tabs than the allowed limit. Delete few custom tabs to install this tool.

2.	 Orphan Trigger:
Few SFDC org template have orphaned trigger which might throw the below error.   

Delete the following triggers & try the install process.
adduserskillgroup
deleteuserstoskillgroup
completefirstresponsemail
onpsucreationbeforeinsert
completefirstresponsecasecomment
defaultentitlement
attachscreenspopcontacttransacrtipt.
Uninstall
	Follow these steps to uninstall this unmanaged package.
1.	Navigate to setup menu.
2.	Search for “Installed Packages”.
3.	Click “uninstall” link against DatasetManager.

 

