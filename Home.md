# Endevor Extractor, v1.1.0

The extension is delivered as-is and The extension is published under GNU LGPL v3 open source license.

## What this extension contains?
A jar file allowing to extract source code from Endevor in CLI and with a user interface.

## In what situation should you install this extension?
Whenever the mainframe code is stored in Endevor. The extraction of the source code is a critical piece to achieve end-to-end automation.

## User Interface
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.endevor-extractor/master/screenshots/Connection.png)

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.endevor-extractor/master/screenshots/Selection.png)

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.endevor-extractor/master/screenshots/Action.png)

## Command Line Interface (CLI)
The easiest way is to generate the batch file from the UI but it can of course be done manually with the following parameters.
-url <url>              Endevor REST API Url (Mandatory)

-login <login>          Endevor REST API Login (Mandatory)

-password <password>    Endevor REST API Login (Mandatory)

-instance <instance>    Instance name (Mandatory)

-env <env>              Environment (Mandatory)

-stage <stage>          Stage (Mandatory)

-folder <folder>        Target Folder (Mandatory)


-system <system> [*]    System (Default: *)

-sbs <sbs> [*]          Sub-System (Default: *)

-type <type> [*]        Type (Default: *)

-filter <filter> [*]    Filter elements by name (Default: *)

## CAST AIP compatibility

### This extension is compatible with:
Any version of CAST

### Supported DBMS servers
Any DB 

### Endevor compatibility
Endevor 18 or higher

## Bug Fix List
* None so far

## Download and installation instructions

Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)
