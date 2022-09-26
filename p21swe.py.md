![](https://github.com/prithwis/parashar21/raw/main/images/p21-header-003.png)<br>
This file contains the following functions <br>
## C01_configSWE()
Configures the Swiss Ephemeris with appropriate parameters, including the Ayanamsha. <br>
## C02_parsePersonData(P) 
Data of a specific person, taken from a row of the Pandas dataframe is placed in a python dictionary, namely _p21.chart_, that will eventually be converted into a JSON object and loaded into MongoDB. <br>
## C03_convertDates()
Calendar dates are converted to Universal dates and the exact value of the Ayanamsha is determined.<br>
## C04_calculateGrahaPositions()
The astronomical longitudes of the different Grahas and the Ascendant is calculated along with the retrograde status of certain planets is determined. This data is stored in two global lists bLon, bRet.<br>
## C05_buildGLonGRet()
The longitude, retrograde status determined in the previous function are packaged into two directories, _p21.GLon_(gitude), _p21.GRet_(rograde)  after subtracting the Ayanamsha value from the astronomical longitude to get the longitude used in Hindu Astrology. These two directories are packed inside a larger dictionary _p21.GLonRet_<br><br>
In case the Swiss Ephermis software is not availble, then equivalent software has to used to create and populate the four structures, namely _p21.chart, p21.GLon, p21.GRet, p21.GLonGRet._<br>
## 😸C61_Cast2JSON()
The core functionality of the Parashar21 concept is implemented here, where we first transfer natal data (date, time of birth) FROM flat, CSV format THROUGH Python dictionaries, p21.GLon, p21.GRet and then, after significant value addition, in terms of Lords, Positions, Aspects, Conjuncts & States, TO rich JSON objects described in p21.selCols for onward transmission to, storage in and retrieval from a MongoDB database.