![](https://github.com/prithwis/parashar21/raw/main/images/p21-header-003.png) <br> <br>
This file holds most of the major functions required to convert the basic horoscope into a rich JSON object. Some of the key functions are listed here. The rest can be deduced by looking at the code. <br> <br>
These functions implement, or rather calculate the **PAC** or **Position-Aspect-Conjunct** data that is recommended by KNRao in his book, _Learn Hindu Astrology Easily_. <br>
## Long2Rashi(x)
The longitude of a Graha is converted into the Rashi of the chart where it resides. The logic changes depending on whether we are working with _p21.ChartType_ = 'Rashi' or 'Navamsa'. Parameter x is a tuple consisting of Graha Name and Longitude from list derived from the dictionary _p21.GLon_.
## R11_LocateGrahaInRashi()
Creates a dictionary _p21.GRashiN_ that stores the Rashi number for each Graha as determined by the Long2Rashi() function.
## C10_DetermineBhavs()
Determines and stores the Bhava in list BhavN. For example, BhavN[1] has Rashi Number corresponding to First Bhav and BhavA[2] has the Rashi name 
corresponding to Second Bhava
## C11_DetermineLord()
Determines the Lord of each Bhava. Determines the Rashi number where each Lord resides. Determines the Rashi name where each Lord resides.
## C12_BhavOfGraha_Lord()
First Determines the Bhava where Each planet resides. Lagna always resides in First Bhava. Then Determines the Bhav where each Lord resides.
## C21_DeterminePositions()
Calls a number of other functions to determine whether <br>
**C21A_checkGexa(x,level = 'low')** : Graha is exalted. There is a low precision determination and high precision determination. Default is Low<br>
**C21B_checkLexa(x)** : Lord is exalted <br>
**C21C_checkGdeb(x, level = 'low')** : Graha is debilitated <br> 
**C21D_checkLdeb(x)**: Lord is debilitated <br>
**C21E_checkm3G(x)** : Present in MoonTrikon position <br>
**C21F_checkOwnHG(x)** : Present in Own House or Not <br>
**C21G_checkfen(x,Z)** : Present in Friend, Enemy, Neutral house <br>
Creates a dictionary _p21.Positions_ that is appended to the _p21.chart_ dictionary
## C31_DetermineAspects()
Determines which Graha and Lord aspects other Grahas and Lords and creates a dictionary _p21.Aspects_, that is appended to the _p21.chart_ main dictionary
## C41_DetermineConjuncts()
Determines which Grahas and Lords are conjunct with each other and creates a dictionary _p21.Conjuncts_, that is appended to the _p21.chart_ main dictionary

## Utility Functions
Here is list of functions that are used in other functions to carry out housekeeping work<br>
**appendDict(d1,d2)** : Append one dictionary to another<br>
**d2l** : Convert a dictionary to a list <br>
**l2d**: Convert a list to a dictionary <br>
**RashiGapA(R2,R1)** : Gap between two Rashis<br>
**addToD(x,D,y)** : Add an element as a member of a set that is defined as the value of dictionary <br>
**csidtil(D)** : This is a weird one. Convert a dictionary keys into strings without which it cannot be stored in MongoDB<br>



