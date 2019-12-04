### Configuring your flow bench

## NOTE!! THIS IS VERY MUCH A WORK IN PROGRESS.
## ONLY CURRENTLY USED AS A PLACE TO NOTE THINGS THAT NEED DOCUMENTING LATER



#define calibrationPlateHighCFM 100 // flow rate for large calibration orifice @ 28"WG
#define calibrationPlateMedCFM 50 // flow rate for small calibration orifice @ 28"WG
#define calibrationPlateLowCFM 10 // flow rate for small calibration orifice @ 28"WG



# define minTestPressurePercentage 80 
  This is the lowest test pressure under which the bench will generate accurate results.
  It compares the current reference pressure against the reference value stored for no test piece
  When the test pressure is X% of the calibration value it will give a warning on the screen
  
