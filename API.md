## API Overview

From V1 Beta Release #9 the controller can be interrogated via simple serial API. All functions that are available in the LCD menu are also accessible via the API using a simple state interrogation > response protocol.

There are also some additional debug functions that are only available to the API.

API functions are accessed using the following commands. NOTE: API commends are case sensitive!






## General Commmands

'V' - Return firmware version

'F' - Return flow value in cfm

'T' - Return temperature value in deg C

'H' - Return humidity value in RH

'R' - Return reference pressure value in in/h2o

'B' - Return barometric Pressure in KPa







## Debug Commands


'M' - Return MAF Data (NOTE: will only return data if flow > 0)

'D' - Debug MAF on

'd' - Debug MAF off

'v' - System voltage

'm' - Return MAF sensor voltage

'b' - Return Baro sensor voltage

'r' - Return reference pressure sensor voltage

'h' - Return humidity sensor voltage

't' - Return temperature sensor voltage





## Calibration commands

'L' - Perform Leak test calibration [+return ok/nok]

'l' - Perform leak test [+return ok/nok]

'O' - Perform offset calibration [+return ok/nok]



NOTE: not all commands available in V1 Beta Release #9. Additional commands available from Build 20080201
