## API Overview

From V1 Beta Release #9 the controller can be interrogated via simple serial API. All functions available in the menu are accessible via the API using a simple state interrogation > response protocol.

There are also some additional debug functions that are only available to the API.

API functions are accessed using the following commands. NOTE: API commends are case sensitive!

'V' - Return firmware version

'F' - Return flow value in cfm

'T' - Return temperature value in oC

'H' - Return humidity value in RH

'R' - Return reference Pressure value in in/h2o

'B' - Return barometric Pressure in KPa

'M' - Return MAF Voltage

'D' - Debug MAF on

'd' - Debug MAF off

'v' - System voltage

'L' - Perform Leak test calibration [+return ok/nok]

'l' - Perform leak test [+return ok/nok]

'O' - Perform offset calibration [+return ok/nok]

