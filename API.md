## API Overview

From V1 Beta Release #9 the controller can be interrogated via simple serial communications. All features available in the menu are accessible via the API using a simple state interrogation > response protocol

API functions are accessed using the following commands

'V' - Return firmware version

'L' - Perform Leak test calibration [+return ok/nok]

'l' - Perform leak test [+return ok/nok]

'O' - Perform offset calibration [+return ok/nok]

'F' - Return flow value in cfm

'T' - Return temperature value in oC

'H' - Return humidity value in RH

'R' - Return reference Pressure value in in/h2o

'B' - Return barometric Pressure in KPa