# 1: Introduction
This project aims to build an extensible automated report generator for several surveys conducted at Curtin Singapore.

## 1.1: Background
For several regular student surveys conducted at Curtin Singapore (Curtin University Student Survey on Lecturer, Curtin College Unit and Lecturer Survey etc.), individual survey reports for each lecturer and unit have to be generated. There are easily **three to four hundreds** reports to be generated annually.

The project has the following components in the report generation:
1. Several csv files are loaded:
    * Survey data: this is all the survey answers
    * Report data: this is the list of reports to be generated
2. Report template in Microsoft Word template format (*.dotx)
3. Destinations to export all survey reports

## 1.2: Icon
The project icon iss made by <a href="https://www.flaticon.com/authors/flat-icons" title="Flat Icons">Flat Icons</a> from <a href="https://www.flaticon.com/" title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a>

## 1.3: License
This project belongs to the intellectual property of Curtin Singapore and shall not be in any means reproduced or distributed without permission of the owner.

# 2: Project Structure
This projects is a simple client WPF application which makes use of:
* Reading CSV files using ``` Microsoft.VisualBasic.FileIO.TextFieldParser```
* Processing data using multi-threads
* Writing report in Word and export into PDF using ```Microsoft.Office.Interop.Word```
* Writing CSV files

# 3: Manual
## 3.1: Installation
## 3.2: Walkthrough

# 4: Releases

|Version Number|Release Number|Release Date|Remarks|
|:-|:-|:-|:-|
|1.0.0|1|27/2/2019|-|
|1.1.0|2|28/2/2019|-|
|1.1.0|3|11/3/2019|-|
 