### Vulnerabilities scanning of Windows using OVAL

Using open vulnerability assessment language(OVAL), it is possible to determine the compliance/patching/vulnerability status of any windows system. To accomplish this, you need to have OVAL interpreter and OVAL definitions. There are open-source(openscap) as well as commercial solutions(Qualys) are available.  

In open-source case, you can make use of ovaldi interpreter and oval definitions from MITRE.

There are four OVAL compliance classes as given below:

* Compliance - checks that the installation is compliant with recommended security practices.
* Inventory - checks that produce results of what is installed.
* Patch - these test indicate patching status
* Vulnerability - tests that verify if there are vulnerabilities present on the machine.
* Miscellaneous - tests in misc category

## Installation of OVAL Interpreter on Windows 

* Visit Sourceforge page to download Ovaldi Interpreter file (32-bit or 64-bit depending on your Windows version):
https://sourceforge.net/projects/ovaldi/files/ovaldi/5.10.1%20Build%207/
It is recommended to always choose the latest ovaldi build. e.g. ovaldi-5.10.1.7 is the LATEST at present.
* Unzip the EXE file to a directory - say, c:\Program files\OVAL
* Now, a directory "ovaldi-5.10.1.7-x64" will be created under directory "c:\Program files\OVAL"
* Check if "ovaldi.exe" file is available in installation directory.

## Downloading of OVAL definitions

Now, it is time to download OVAL definitions for various categories like compliance, inventory,patch, vulnerability etc.
For this, visit OVAL repository contents site from MITRE - http://oval.mitre.org/rep-data/index.html

Please remember, you have to download oval definitions as per your "ovaldi" program version. 

In our present case, ovaldi interpreter program version is 5.10. So, you have to download oval definitions corresponding to this version as given below:

* Compliance checks: http://oval.mitre.org/rep-data/5.10/org.mitre.oval/c/index.html
* Inventory checks: http://oval.mitre.org/rep-data/5.10/org.mitre.oval/i/index.html
* Patch checks:http://oval.mitre.org/rep-data/5.10/org.mitre.oval/p/index.html
* Vulnerability checks:http://oval.mitre.org/rep-data/5.10/org.mitre.oval/v/index.html

## Special note about change of Ovaldi definitions

MITRE site(http://oval.mitre.org/) is now having "archive" status and will no longer be updated. A new site for oval definitions is setup by Center for Internet Security - https://oval.cisecurity.org/repository/download

So, various oval checks for compliance,vulnerability, patching etc. for ovaldi-5.10 are required to be downloaded from  here:

* Compliance checks: https://oval.cisecurity.org/repository/download/5.10/compliance
* Inventory checks: https://oval.cisecurity.org/repository/download/5.10/inventory
* Patch checks: https://oval.cisecurity.org/repository/download/5.10/patch
* Vulnerability checks: https://oval.cisecurity.org/repository/download/5.10/vulnerability

Please choose the appropriate oval definition file depending on your platform/family. 
e.g. for Vulnerability analysis of Windows 10 system, download url for oval definition will be https://oval.cisecurity.org/repository/download/5.10/vulnerability/microsoft_windows_10.xml

It is recommended to rename the file to a specific category for easy identification .e.g. 
for vulnerability  scanning - the file "microsoft_windows_10.xml" can be renamed as "microsoft_windows_10_vulnerability.xml".

The same logic can be applied for compliance, inventory and patch feeds.

### Executing Vulnerability scan:
It is assumed that ovaldi.exe is installed in d:\OVAL\ovaldi-5.10.1.7-x64

D:\OVAL>d:\OVAL\ovaldi-5.10.1.7-x64\ovaldi.exe -m -a "d:\OVAL\ovaldi-5.10.1.7-x64\xml" -o d:\OVAL\microsoft_windows_10_vulnerability.xml -r 20170831-win10-results.xml -x 20170831-win10-results.html -d 20170831-system-charcterstics.xml

The above command will check vulnerabilities that are present on the system. Of course, only the vulnerabilities defined in the database (microsoft_windows_10_vulnerability.xml) will checked.

An explanation for various command line options is given below:

Option -m. Don't check md5 sum of oval definitions file (in this case that is microsoft.windows.7.vulnerability.xml).

Option -a specifies where all the auxiliary files necessary for interpreter are. For example, default style sheet file is there, also, XML definitions and tests are also there. The default value of this option assumes that you are running ovaldi in its base directory (i.e. where it is installed) so it has to be specified in order for everything to work.

Option -o specifies oval definition file to use.

Option -r specifies XML result file. The default value is results.xml and in the case of multiple runs, default file name will be overwritten. So, using this option prevents that from happening.

Option -x specifies HTML result file. This file is generated from XML result file by applying style sheet (XSL) file. Default file is used if none is specified on the command line.

Option -d specifies in which file will be saved system characteristics, i.e. installed options, existing files, etc. used during interpreter run of oval definition file.


Typical output for the above command will be:
`
D:\OVAL>d:\OVAL\ovaldi-5.10.1.7-x64\ovaldi.exe -m -a "d:\OVAL\ovaldi-5.10.1.7-x64\xml" -o d:\OVAL\microsoft_windows_10_vulnerability.xml -r 20170831-win10-results.xml -x 20170831-win10-results.html -d 20170831-system-charcterstics.xml

----------------------------------------------------
OVAL Definition Interpreter
Version: 5.10.1 Build: 7
Build date: Apr 10 2014 06:41:32
Copyright (c) 2002-2014 - The MITRE Corporation
----------------------------------------------------

Start Time: Thu Aug 31 15:45:04 2017

 ** parsing d:\OVAL\microsoft_windows_10_vulnerability.xml file.
    - validating xml schema.
 ** checking schema version
     - Schema version - 5.10
 ** skipping Schematron validation
 ** creating a new OVAL System Characteristics file.
 ** gathering data for the OVAL definitions.
      Collecting object:  FINISHED
 ** saving data model to 20170831-system-charcterstics.xml.
 ** running the OVAL Definition analysis.
      Analyzing definition:  FINISHED
 ** applying directives to OVAL results.
 ** OVAL definition results.

    OVAL Id                                 Result
    -------------------------------------------------------
    oval:org.mitre.oval:def:29117           true
    oval:org.cisecurity:def:1379            true
    oval:org.mitre.oval:def:18343           true
    .....
    ......   
    oval:org.cisecurity:def:1233            error
    oval:org.cisecurity:def:1238            error
    oval:org.cisecurity:def:720             error
    oval:org.cisecurity:def:1802            error
    oval:org.cisecurity:def:1242            error
    oval:org.cisecurity:def:736             error
    oval:org.cisecurity:def:1256            error
    -------------------------------------------------------


 ** finished evaluating OVAL definitions.

 ** saving OVAL results to 20170831-win10-results.xml.
 ** running OVAL Results xsl: d:\OVAL\ovaldi-5.10.1.7-x64\xml\results_to_html.xsl.

`

Once "ovaldi" program has finished its execution, there will be three new files in the directory.
* System characterstics file - 20170831-system-charcterstics.xml
* XML file - 20170831-win10-results.xml
* HTML report file - 20170831-win10-results.html
* ovaldi.log - log file for any debugging/analysis. 

Open the HTML report file in browser to see the vulnerability report of the system.
### ovaldi-scap batch file
```
@echo off
REM This program runs a SCAP-based vulnerability scan of the system at periodic intervals and send the report to a centralized server

SET program_name="d:\OVAL\ovaldi-5.10.1.7-x64\ovaldi.exe"
SET xml_dir="d:\OVAL\ovaldi-5.10.1.7-x64\xml"
SET vuln_xml_file="d:\OVAL\microsoft_windows_10_vulnerability.xml"
SET results_xml="20180410-win10-results.xml"
SET results_html="20180410-win10-results.html"
SET system_characerstics="20180410-system-characertstics.xml"

%program_name% -m -a %xml_dir% -o %vuln_xml_file% -r %results_xml% -x %results_html% -d %system_characterstics%
```