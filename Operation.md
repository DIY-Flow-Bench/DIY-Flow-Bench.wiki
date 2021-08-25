Operation of the bench is relatively simple. 

The WebUi shows the current status of the flown bench and provides the interface to control its operation. The webUI is split up into two main sections, the Dashboard and the Configuration page.

## Dashboard

The dashboard shows the current sensor value readings

- Flow in cfm
- Reference pressure in inches of water (in/aq)
- Pitot pressure differential (in/aq)
- Ambient temperature
- Barometric pressure
- Relative humidity

The dashboard also contains controls to operate the bench

- Refresh - Update the sensor values
- On - Stream sensor values until off button is pressed. 
- Off - stop sensor value update.

In addition the On/Off buttons also control the GPIO outputs for the vacuum source.

## Configuration

The configuration page contains the configuration settings for the flown bench. Settings can be modified by typing directly into the relevant field. The updated values can then be saved using the save button.

### File Manager

The file manager dialog allows the user to view and edit the contents of the local file server, including downloading, deleting and uploading files

### Status

The status dialog shows the current system status to the user. This is especially useful if you want to view what settings are set in the configuration file.