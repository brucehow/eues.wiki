# Installation Instructions

TODO

# User Guide

**Choose File** - Select the path to the file you wish to analyse.  Only Microsoft Excel files (.xlsx) are accepted.

**Column Analysed** - Input the column name of the calibrated data within the input file.  This is case sensitive.

**Sample Rate Used** - Input the intervals of the time column within the input file.  This is written in seconds and should be an integer.

**Start Time** - Input the time that the analysis will begin at.  Time must be given as the sum of hours between the first time in the file and desired starting time (e.g. if the starting time and date of the file is 00:00:00 February 1,  and desired start time is 12:00:00 Feb 2, then the start time would be 36).  Only integers are accepted.

**End Time** - Input the time that analysis will conclude at.  Similar to the start time, this is given as an integer that sums the total hours between the starting time of the file and desired end time of analysis.

**Wavelet Type** - Select the mother wavelet type to be used for the analysis.

**Generate Results** - Outputs information to the system display.  

**Export Results** - Creates a text file containing reconstructed data information and a CSV file of the EUE analysis.  Results must be generated first, and the created files will be sent to the output file.


### Other Notes

* First column in the input file must contain the date in dd/ww/yyyy format.  
* Second column must contain the time in hh:mm:ss format.
* The column containing the calibrated data can be anywhere else.



