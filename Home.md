![](https://github.com/prithwis/parashar21/raw/main/images/p21-header-003.png)
# Overview
Parashar21 is scheme to store horoscope chart data, not just as an image, but in a manner that can retrieved on the basis of one or more conditions. The conditions include but are not limited to _aspects, conjuncts, exaltations, debilitations_ of grahas (or planets) and bhavs (or houses) as defined in Hindu astrology. Since these qualities or features of the horoscope chart are being stored, the same can be used to detect the presence of specific _Yogs_ as well. The motivation behind this project is articulated in this LinkedIn article [Astrology - An application of Data Science](https://www.linkedin.com/pulse/astrology-an-application-data-science-prithwis-mukerjee/).
# Components
Given the complexity of the exercise, we have tried to break up the project into a set of reasonably independent modules that are explained below
## 1 Casting Horoscope Chart
Horoscope data is provided in the form of a [CSV file](https://github.com/prithwis/parashar21/blob/main/data/Test5Data.txt) with the following columns: <br>
**Gender,Voc1_Cat,Voc1_Det,Voc2_Cat,Voc2_Det,Voc3_Cat,Voc3_Det,DoB_Day,DoB_Mon,DoB_Year,DoB_Time,TZ_Off,TZ_OffHours,PoB_Lat,PoB_Lon,TZ_Name,TZ_Type,Name** <br>
where the column names are self-explanatory. The 3 Vocation Categories (and accompanying details) are strictly for documentation purposes and are not used for any computation. They can be used to store any text information about the person. This CSV file is converted into a Pandas dataframe for subsequent processing <br> <br>
One or more rows of the CSV file are processed to create the basic horoscope consisting of the Longitudes of the grahas and their Retrograde status. This is done with the [Python version](https://pypi.org/project/pyswisseph/) of the [Swiss Ephemeris](https://www.astro.com/swisseph/swephinfo_e.htm) software using the user-defined functions in the library p21swe.py written as per this [documentation](https://www.astro.com/swisseph/swephprg.htm). <br>
**C01_configSWE()**: configures the Swiss Ephemeris with appropriate parameters, including the Ayanamsha. <br>
**C02_parsePersonData(P)** : Data of a specific person, taken from a row of the Pandas dataframe is placed in a python dictionary, namely _p21.chart_, that will eventually be converted into a JSON object and loaded into MongoDB. <br>
**C03_convertDates()**:Calendar dates are converted to Universal dates and the exact value of the Ayanamsha is determined.<br>
**C04_calculateGrahaPositions()** : The astronomical longitudes of the different Grahas and the Ascendant is calculated along with the retrograde status of certain planets is determined. This data is stored in two global lists bLon, bRet.<br>
**C05_buildGLonGRet()**: The longitude, retrograde status determined in the previous function are packaged into two directories, _p21.GLon_(gitude), _p21.GRet_(rograde)  after subtracting the Ayanamsha value from the astronomical longitude to get the longitude used in Hindu Astrology. These two directories are packed inside a larger dictionary _p21.GLonRet_<br>
In case the Swiss Ephermis software is not availble, then equivalent software has to used to create and populate the four structures, namely _p21.chart, p21.GLon, p21.GRet, p21.GLonGRet._<br>




