# Play Freeboard!

## Project Description

This repository contains a script for retrieving location-specific storm event data from the Precipitation Frequency Data Server published by the National Oceanic and Atmospheric Administration (NOAA).  Data from the storm event can be used to establish or to evaluate freeboard for secondary containment berms used to control spills from storage tanks. See Spill Prevention, Control, and Countermeasure Plan (SPCC Plan) regulations at 40 CFR 112.8(c):  bulk storage tank containments need to have sufficient freeboard to contain precipitation.

### Credits

This repository reused material from [NOAA](https://hdsc.nws.noaa.gov/pfds/).

### Command Line Interface Usage

display version: `python freeboard.py --version`  
display help: `python freeboard.py --help`  
retreive default 25-yr/24-hr storm event data: `python freeboard.py [LAT] [LON]`  

### Disclaimer

The United States Environmental Protection Agency (EPA) GitHub project code is provided on an "as is" basis and the user assumes responsibility for its use.  EPA has relinquished control of the information and no longer has responsibility to protect the integrity , confidentiality, or availability of the information.  Any reference to specific commercial products, processes, or services by service mark, trademark, manufacturer, or otherwise, does not constitute or imply their endorsement, recommendation or favoring by EPA.  The EPA seal and logo shall not be used in any manner to imply endorsement of any commercial product or activity by EPA or the United States Government.


