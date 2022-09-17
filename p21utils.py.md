This file holds most of the major functions required to convert the basic horoscope into a rich JSON object. Some of the key functions are listed here. The rest can be deduced by looking at the code.
## Long2Rashi(x)
The longitude of a Graha is converted into the Rashi of the chart where it resides. The logic changes depending on whether we are working with _p21.ChartType_ = 'Rashi' or 'Navamsa'. Parameter x is a tuple consisting of Graha Name and Longitude from list derived from the dictionary _p21.GLon_.
## R11_LocateGrahaInRashi()
Creates a dictionary _p21.GRashiN_ that stores the Rashi number for each Graha as determined by the Long2Rashi() function.
## Utility Functions
Here is list of functions that are used in other functions to carry out housekeeping work<br>
**appendDict(d1,d2)** : Append one dictionary to another<br>
**d2l** : Convert a dictionary to a list <br>
**l2d**: Convert a list to a dictionary <br>
**RashiGapA(R2,R1)** : Gap between two Rashis<br>
**addToD(x,D,y)** : Add an element as a member of a set that is defined as the value of dictionary <br>
**csidtil(D)** : This is a weird one. Convert a dictionary keys into strings without which it cannot be stored in MongoDB<br>



