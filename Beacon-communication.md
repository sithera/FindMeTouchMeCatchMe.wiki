# Communication with beacons

For communication with beacons rangingAndDisplaying class was created.

### TrustEveryOne <void>
Enables usage of uncertified https requests.
Needs to be started in onStart() method

### cleanOldBeaconsAfter <void> 
Removes beacons which were discovered long time ago from list (based on beacon timestamp).
Arguments : TIME_IN_HOURS <double>, time after which beacon will be cleared from the list.
Runs in a separate thread, to stop thread the "threadsShouldBeRunning" property should be set to false.

### startRangingBeacons <void>
Starts beacon ranging in region "ourRegion". 
Puts beacon along with it's timestamp in "currentBeacons" list. 

### makeKey <String>
Creates a unique key for each beacon based on their major and minor

### sendRequest <void>
Creates a http post request to telemabk server, sends facebook token. 
