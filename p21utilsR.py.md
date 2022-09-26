![](https://github.com/prithwis/parashar21/raw/main/images/p21-header-003.png) <br> <br>
Functions defined in this file are used for formatting and printing of horoscope data in human-readable format. The important functions are as follows :
## R511_parseChartData(c)
This takes the JSON object retrieved from MongoDB and set the global variables that would be used to print reports.
## Drawing Charts
Data for each house in the chart is generated in **generateChartTxt()** and then one of the following functions are used to plot the actual chart using matplotlib. These are then stored as PNG files
### R12B_drawChart_Bengal()
This generates the chart in the East India or Bengal style
### R12B_drawChart_South()
This generates the chart in the South India style
### R12B_drawChart_North()
This generates the chart in the North India style
## Printable Reports
Reports that include the charts in PNG format along with text explanations are created using the following functions.
### R01_CreateReportDoc(cqs,pS)
Creates the MS-WORD document for reports that contain details of multiple charts pulled from the database.  Certain parameters are passed from the calling program and used to enhance the quality of the report.
### R01A_CreateReportDoc(id = 'dummy')
A simplified version of R01_CreateReportDoc meant for reports that have only a single chart.
### R512_FormatPage(repStyle = 'MultiChart')
This is where the formatting of the report is done. This calls additional helper functions, **R13A_ShowTrueDict(desc,tDict), R13B_ListPositions(text,L), R13C_ListPositions(text,L)** to unbundle lists, dictionaries for printing


 
