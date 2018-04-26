### Reference application and demos

The repository [amv-access-sdk-android-reference-app](https://github.com/amv-networks/amv-access-sdk-android-reference-app) 
contains a working example app and demo implementation which uses `amv-hm-access-sdk`. It can be used
to get started quickly with your own app.

We expect additional demo applications to be released in the future.

### Connect to device and unlock doors
The following example should roughly outline the communication setup and show how to send commands. It assumes that at least one valid access certificate is present.
These lines of code will:
- connect to a device with an access certificate
- wait till connection is authenticated
- request the vehicle state
- send `unlock_doors` command when doors are locked
- disconnect

```java
CountDownLatch countDownLatch = new CountDownLatch(1);

AccessApiContext apiContext = AccessApiContext.builder()
    .baseUrl("BASE_URL")
    .appId("APP_ID")
    .apiKey("API_KEY")
    .build();

Log.d("", "Create AccessSdk instance");
AccessSdk accessSdk = AmvAccessSdk.create(this, apiContext);

Log.d("", "Initialize AccessSdk");
accessSdk.initialize().blockingFirst();

Log.d("", "Create CommandFactory");
CommandFactory commandFactory = accessSdk.commandFactory();

Log.d("", "Create BluetoothCommunicationManager");
BluetoothCommunicationManager communicationManager = accessSdk
    .bluetoothCommunicationManagerFactory()
    .createCommunicationManager();

Log.d("", "Start observing incoming vehicle updates for door lock state");
communicationManager.observeVehicleState()
    // filter commands that include DoorLockState
    .map(VehicleState::getDoorLockState)
    .filter(Optional::isPresent)
    .map(Optional::get)
    .delay(333, TimeUnit.MILLISECONDS)
    .subscribe(doorLocksState -> {
    	Log.d("", "Got door locks state: locked=" + doorLocksState.isLocked());

    	if (doorLocksState.isLocked()) {
            Log.d("", "Send unlock doors command");
            communicationManager.sendCommand(commandFactory.unlockDoors())
                .subscribe(success -> {
    	            Log.i("", "Command 'UNLOCK_DOORS' sent.");
                });
    	} else {
            communicationManager.terminate()
                .doOnNext(success -> Log.d("", "terminate() yielded: " + success))
                .doOnError(e -> Log.e("", "Error while terminate()", e))
                .doOnComplete(() -> {
                    Log.i("", "terminate() completed");
            	    countDownLatch.countDown();
                })
                .subscribe();
    	}
    });

Log.d("", "Start observing bluetooth connection state");
communicationManager.observeConnectionState()
    .map(ConnectionStateChangeEvent::getCurrentState)
    .subscribe(currentState -> {
    	if (currentState.isAuthenticated()) {
            Log.d("", "Connection has been authenticated");
            Log.d("", "Asking for vehicle state to be transmitted");
            communicationManager.sendCommand(commandFactory.sendVehicleStatus())
                .subscribe(success -> {
    	            Log.i("", "Command 'SEND_VEHICLE_STATE' sent.");
                });
    	} else if (currentState.isConnected()) {
            Log.d("", "Connection has been established");
    	} else if (currentState.isDisconnected()) {
            Log.d("", "Connection has been lost");
    	} 
    });

AccessCertificatePair accessCertificatePair = accessSdk.certificateManager()
    .getAccessCertificates()
    .filter(certPair -> certPair.getDeviceAccessCertificate().isValidNow())
    .filter(certPair -> certPair.getVehicleAccessCertificate().isValidNow())
    .firstOrError()
    .blockingGet();

communicationManager.startConnecting(accessCertificatePair)
    .subscribe(success -> {
    	Log.i("", "Started connecting");
    });

countDownLatch.await();
```