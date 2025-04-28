The DIYFB project has been developed to provide a fully featured flow bench that is comparable with modern commercial benches. Our overall goal is to match and exceed current industry standards.

The list below outlines the specifications and current feature set 

## Measurement Units

#### Mass Flow
* KGH - Kilogram per hour

#### Volumetric Flow 
* CFM - Cubic Feet Per minute

#### Velocity
* M/Sec - Metres per second

#### Differential Depression
* inH2O - Inches of Water

#### Temperature
* Degrees Celcius
* Degrees Farenheit

#### Barometric Pressure
* Millibar (hPa) - Millibar / Hecto Pascal

#### Humidity
* %RelH - Percent Relative Humidity

## Supported Measurement Standards

* ISO 1585 (25°C(68°F) 100kPa  0%RH)
* ISO 5011 (20°C(68°F) 1atm(101.3kPa) 50%RH)
* ISA (15°C(59°F) 1atm(101.325kPa)  0%RH)
* ISO 13443 (15°C(59°F) 1atm(101.325kPa)  0%RH)
* ISO 2533 (15°C(59°F) 1atm(101.325kPa)  0% RH)

## Control Schemas

#### Mass Flow
* KGH - Derived from MAF sensor transfer function

#### Volumetric Flow 
* ACFM - [Actual CFM] Calculated from Mass flow (KGH) at current Baro, Temp and Humidity (from BME280)
* ACFM @ pRef - ACFM transposed for specified pRef (Depression in CFM). NOTE: Can be used for variable depression measurement
* SCFM - [Standard CFM] - ACFM transposed for specified standard reference conditions

## Environmental Compensation

## Calibration Schema

## Integrated Tools

## General Accuracy
