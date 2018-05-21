### Vulnerabilities scanning of Windows using OVAL

Using open vulnerability assessment language(OVAL), it is possible to determine the compliance/patching/vulnerability status of any windows system. To accomplish this, you need to have OVAL interpreter and OVAL definitions. There are open-source(openscap) as well as commercial solutions(Qualys) are available.  

In open-source case, make use of open-source interpreter (ovaldi) and open-source oval definitions from MITRE.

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

Please remember, you have to download oval defintions as per your "ovaldi" program version. 

In our present case, ovaldi interpreter program version is 5.10. So, you have to download oval defintions corresponding to this version as given below:

* Compliance checks: http://oval.mitre.org/rep-data/5.10/org.mitre.oval/c/index.html
* Inventory checks: http://oval.mitre.org/rep-data/5.10/org.mitre.oval/i/index.html
* Patch checks:http://oval.mitre.org/rep-data/5.10/org.mitre.oval/p/index.html
* Vulnerability checks:http://oval.mitre.org/rep-data/5.10/org.mitre.oval/v/index.html

## Special note about change of Ovaldi definitions

MITRE site(http://oval.mitre.org/) is now having "archive" status and will no longer be updated. A new site for oval defintions is setup by Center for Internet Security - https://oval.cisecurity.org/repository/download

So, various oval checks for compliance,vulnerability, patching etc. for ovaldi-5.10 are required to be downloaded from  here:

* Compliance checks: https://oval.cisecurity.org/repository/download/5.10/compliance
* Inventory checks: https://oval.cisecurity.org/repository/download/5.10/inventory
* Patch checks: https://oval.cisecurity.org/repository/download/5.10/patch
* Vulnerability checks: https://oval.cisecurity.org/repository/download/5.10/vulnerability

Pleae choose the appropriate oval defintion file depending on your platform/family. 
e.g. for Vulnerability analysis of Windows 10 system, download url for oval definition will be https://oval.cisecurity.org/repository/download/5.10/vulnerability/microsoft_windows_10.xml

It is recommended to rename the file to a specific category for easy identification .e.g. 
for vulnerability  scanning - the file "microsoft_windows_10.xml" can be renamed as "microsoft_windows_10_vulnerability.xml".
The same logic can be applied for compliance, inventory and patch feeds.
