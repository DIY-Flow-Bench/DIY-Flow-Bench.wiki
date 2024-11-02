Operation of the bench is relatively simple. 

The WebUi shows the current status of the flow bench and provides the interface to control its operation. The webUI is split up into three main sections, the Dashboard, flow graph and the Configuration page.

## Dashboard

The dashboard shows the current sensor value readings

- Flow in cfm
- Reference pressure in inches of water (in/aq)
- Pitot pressure differential (in/aq)
- Ambient temperature
- Barometric pressure
- Relative humidity

You can also toggle between the following views by clicking the display tiles

- Flow at actual depression / flow at conversion depression
- Reference Pressure / Differential Pressure
- Swirl / Pitot
- Flow Differential

The dashboard also contains controls to operate the bench

- On - Vac motor output ON. 
- Off - Vac motor output OFF
- Clear Alarm - Clears the currently displayed alarm

As well as controls to save and view data.

### Lift data recording
To record a lift data point, click the 'Save Data' button on the Dashboard to show the lift capture dialog. Select the lift value that you are measuring and then click the 'Capture' button to save the current flow data.

The data is saved to the liftdata.json file in SPIFFS memory and also displayed on the lift graph.

NOTE: Lift point values are determined by the 'Valve Lift Interval' setting on the GUI config tab.

## Flow Graph
Clicking on the 'Data Tab' displays the Flow Graph. This is a graphical representation of the Flow data stored in liftdata.json

Currently this data is very basic, but it gives you an opportunity to visualise the flow characteristics of the object you are measuring across a range of lift values.

Currently there is no way to natively export an image of the Lift Graph but you can take screen captures using 'screenshots' or whatever your device or operating system supports to manually compare to other traces.

### Lift Data Export
To save the Lift Data to your local computer, click the 'Export' button. This will open a save dialog that will allow you to save the liftdata.json file to your local device.

The data is in JSON format which can easily be imported into Excel or other programs

You can also access the liftdata.json file via the 'Configuration > Files' dialog.

## Configuration

The configuration page contains the configuration settings for the flow bench. Settings can be modified by typing directly into the relevant field. The updated values can then be saved using the save button.

### File Manager

The file manager dialog allows the user to view and edit the contents of the local file server, including downloading, deleting and uploading files

### Status

The status dialog shows the current system status to the user. This is especially useful if you want to view what settings are set in the configuration file.