## Prerequisites

### Environment
Make sure you have the following software installed:
 - Android SDK greater or equal to API v23 (Android 6.0) installed.
 - Java 8


Verifying the Android API version, e.g.:
```bash
$ ls -al <PATH_TO_YOUR_ANDROID_SKD>/platforms
drwxrwx---+ 1 user 0 Feb  7 11:04 ./
drwxrwx---+ 1 user 0 Nov 13 12:27 ../
drwx------+ 1 user 0 Sep  5 09:08 android-23/
drwx------+ 1 user 0 Sep 12 12:51 android-24/
drwxrwx---+ 1 user 0 Jun  7  2017 android-25/
drwx------+ 1 user 0 Aug 21 15:51 android-26/
drwx------+ 1 user 0 Feb  7 11:04 android-27/
```

Verifying the Java version, e.g.:
```bash
$ java -version
java version "1.8.0_151"
Java(TM) SE Runtime Environment (build 1.8.0_151-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.151-b12, mixed mode)
```

Verify the project compiles without errors:
```bash
$ ./gradlew clean assembleRelease --refresh-dependencies --stacktrace
...
BUILD SUCCESSFUL in 1m 29s
```

## Getting Started

### API Credentials
Copy the `application.properties.template` file to `application.properties` and provide your own
credentials. Please keep in mind that storing credentials in plaintext is a security risk and
should not be done in an application used in production. This application uses this approach for
demonstration purposes and for the sake of simplicity. You are responsible for securely storing api
credentials.

### Demo Application
If your backend server runs in demonstration mode, it will create an "application entity" for
demonstration purposes at startup. When you use the credentials of this demo application, the
server will create at least one access certificate associated to a demo vehicle for every newly
registered device.

The demo application can easily be used to play around and get started quickly.
However, you are advised _not_ to use the demo application when building a prototype or integrating your service.

## Usage

The Access SDK handles most of the networking/bluetooth + certificate management.
Most important concepts to keep in mind:
- Make sure there is only one instance of `AccessSdk` created in your application.
- The SDK must be initialized before usage. You can use its functionality only after
the initializing phase has ended successfully.
- On first startup a key pair is generated and registered with your backend server.
- If your backend runs in demonstration mode and you connect with the demo application, a newly registered device will immediately get an example access certificate for a demo vehicle.
- There can only be a single active `CommunicationManager` instance.
- Unless you save a users identity, all information is lost if your application is uninstalled. Reinstalling will start from scratch.

Depending on the implementation you may need additional libraries in your classpath to
successfully compile the source or use all features. You can always contact devs if you need
further information.

### Initializing
The default initialization process will create a key pair and register the new device with the backend server which issues a device certificate on success. Make sure you have a working internet connection when initializing for the first time.
```java
AccessSdkOptions accessSdkOptions = AccessSdkOptionsImpl.builder()
    .accessApiContext(AccessApiContext.builder()
            .baseUrl("https://www.example.com")
            .apiKey("${myAmvApiKey}")
            .appId("${myAmvAppId}")
        .build())
    .build();

AccessSdk accessSdk = AmvAccessSdk.create(appContext, accessSdkOptions)
    .initialize()
    .subscribe(sdk -> {
        Log.i("", "Successfully initialized Access SDK for the first time");
    }, error -> {
        Log.e("", "Error while initializing Access SDK", error);
    });
```

#### Initialize with existing identity
After a first successful initialization process you are able to export the generated `Identity` via the `IdentityManager` (see below). This information can be used to initialize the SDK with an existing identity.

```java
AccessSdkOptions accessSdkOptions = AccessSdkOptionsImpl.builder()
    .accessApiContext(MY_API_CONTEXT)
    .identity(IdentityImpl.builder()
        .deviceSerial(MY_DEVICE_SERIAL)
        .keys(MY_KEY_PAIR)
        .build())
    .build();

AccessSdk accessSdk = AmvAccessSdk.create(appContext, accessSdkOptions)
    .initialize()
    .subscribe(sdk -> {
        Log.i("", "Successfully initialized Access SDK with existing identity");
    }, error -> {
        Log.e("", "Error while initializing Access SDK", error);
    });
```

If the provided `Identity` differs from the previously used one, all local information will be erased before the actual initialize process. If the `Identity` matches the one stored locally, no internet connection is needed. Otherwise, a working internet connection is needed to refetch an existing Device Certificate.

### Identity
After the initialize process ended successfully you can use the `IdentityManager` to retrieve the generated `Identity` object. An `Identity` currently consists of a Device Serial Number and a Key Pair. This information is enough to identify a device and therefore to retrieve all Access Certificates.

#### IdentityManager
```java
AccessSdkOptions accessSdkOptions = /*...*/

IdentityManager identityManager = AmvAccessSdk.create(appContext, accessSdkOptions)
    .initialize()
    .map(AccessSdk::identityManager)
    .blockingFirst();
```
#### Export Identity
The `IdentityManager` has a method called `findIdentity` with which you can export the identity.
```java
Identity identity = identityManager
    .findIdentity()
    .blockingFirst();

String serialNumberHex = identity.getDeviceSerial().getSerialNumberHex();
String publicKeyHex = identity.getKeys().getPublicKeyHex();
String privateKeyHex = identity.getKeys().getPrivateKeyHex();
```

#### Import Identity
```java
BaseEncoding base16 = BaseEncoding.base16().lowerCase();

Identity myIdentity = IdentityImpl.builder()
    .deviceSerial(SerialNumberImpl.builder()
        .serialNumber(base16.decode("${myDeviceSerialHex"))
        .build())
    .keys(KeysImpl.builder()
        .privateKey(base16.decode("${myPrivateKeyHex}"))
        .publicKey(base16.decode("${myPublicKeyHex}"))
        .build())
    .build();

AccessSdkOptions accessSdkOptions = AccessSdkOptionsImpl.builder()
    .accessApiContext(MY_API_CONTEXT)
    .identity(myIdentity)
    .build();

AccessSdk accessSdk = AmvAccessSdk.create(appContext, accessSdkOptions)
    .initialize()
    .blockingFirst();
```


### Certificates
#### CertificateManager

```java
AccessSdkOptions accessSdkOptions = /*...*/

CertificateManager certificateManager = AmvAccessSdk.create(appContext, accessSdkOptions)
    .initialize()
    .map(AccessSdk::certificateManager)
    .blockingFirst();
```
#### Device Certificate
A Device Certifificate is issued or fetched in the initialization process and grants permission to download Access Certificates.
```java
certificateManager.getDeviceCertificate()
    .subscribe(deviceCertificate -> {
        String deviceSerial = deviceCertificate.getDeviceSerial().getSerialNumberHex();
        Log.i("", "Found Device Certificate with serial " + deviceSerial);
    }, error -> {
        Log.e("", "Error while getting Device Certificate", error);
    });
```

#### Access Certificates
Access Certificates are needed to be able to connect to and communicate with an other device.
```java
certificateManager.getAccessCertificates()
    .toList()
    .subscribe(accessCertificates -> {
        int count = accessCertificates.size();
        Log.i("", "Found " + count + " Access Certificates");
    }, error -> {
        Log.e("", "Error while getting Access Certificates", error);
    });
```

##### Download Access Certificates

```java
certificateManager.refreshAccessCertificates()
    .toList()
    .subscribe(accessCertificates -> {
        int count = accessCertificates.size();
        Log.i("", "Downloaded " + count + " Access Certificates");
    }, error -> {
        Log.e("", "Error while getting Access Certificates", error);
    });
```

##### Revoke Access Certificates
Because clients cannot create Access Certificates directly, revoking them by client is currently also not supported. If an Access Certificate should be revoked, it must be done by a backend service which authorizes the request.

### Bluetooth Communication

All bluetooth communication is done via `BluetoothCommunicationManager`:
```java
BluetoothCommunicationManager communicationManager = accessSdk
    .bluetoothCommunicationManagerFactory()
    .createCommunicationManager();
```

Before commands can be sent to a device a connection must be established.
Only after the connection is authenticated the device can be interacted with.
```java
Log.d("", "Start observing bluetooth connection state");
communicationManager.observeConnectionState()
    .map(ConnectionStateChangeEvent::getCurrentState)
    .subscribe(currentState -> {
        if (currentState.isDisconnected()) {
            Log.d("", "Connection has been lost");
        } else if (currentState.isConnected()) {
            Log.d("", "Connection has been established, waiting for authentication.");
        } else if (currentState.isAuthenticated()) {
            Log.d("", "Connection has been authenticated, ready to send commands");
            communicationManager.sendCommand(/*...*/);
        }
    });
```

After everything is set up a connection can be established with a valid access certificate:
```java
AccessCertificatePair accessCertificatePair = accessSdk.certificateManager()
    .getAccessCertificates()
    .filter(certPair -> certPair.getDeviceAccessCertificate().isValidNow())
    .filter(certPair -> certPair.getVehicleAccessCertificate().isValidNow())
    .firstOrError()
    .blockingGet();

communicationManager.startConnecting(accessCertificatePair)
    .subscribe(success -> {
        Log.i("", "Start connecting...");
    });
```

Always make sure to terminate connections after they are not needed anymore.
This is to ensure connections are closed and other devices are able to establish new connections.
```java
communicationManager.terminate()
	.doOnNext(success -> Log.d("", "terminate() yielded: " + success))
	.doOnError(e -> Log.e("", "Error while terminate()", e))
	.doOnComplete(() -> {
		Log.i("", "terminate() completed");
	})
	.subscribe();
```



![Bluetooth Connect Flow](https://raw.githubusercontent.com/amv-networks/amv-access-sdk-android/develop/docs/assets/btle_example_flow_btle_connect.png)



#### Commands
Create commands via [CommandFactory](https://github.com/amv-networks/amv-access-sdk-android/blob/develop/amv-access-sdk-spi/src/main/java/org/amv/access/sdk/spi/communication/CommandFactory.java) and send them to a device via `communicationManager.sendCommand(/*...*/);`. Commands can only be sent on an *authenticated* connection. 

```java
Log.d("", "Create CommandFactory");
CommandFactory commandFactory = accessSdk.commandFactory();
```

Currently, the following commands are supported:
- `lockDoors`: A command for locking the doors on a vehicle.
- `unlockDoors`: A command for unlocking the doors on a vehicle.
- `sendVehicleStatus`: A command representing the request to send the current vehicle state.
- `disconnect`: A command for closing the bluetooth connection on the module side
```java
// ... wait for connection to be authorized
Log.d("", "sending 'unlock door' command ...");
communicationManager.sendCommand(commandFactory.unlockDoors())
    .subscribe(next -> {
        Log.d("", "'unlock doors' command successfully sent.");
    });
```
Sending commands must be done in a sequential manner. Please wait until any previous query is finished before sending further commands. When a command completed successfully, the module will respond with a **vehicle state**. Make sure to subscribe to vehicle state updates via `observeVehicleState`.

Most of the time it is desired to immediately retrieve the vehicle state after a connection has been authenticated:
```java
Log.d("", "Start observing bluetooth connection state ...");
communicationManager.observeConnectionState()
    .map(ConnectionStateChangeEvent::getCurrentState)
    .subscribe(currentState -> {
        if (currentState.isAuthenticated()) {
            Log.d("", "Connection has been authenticated, asking for vehicle state ...");
            communicationManager.sendCommand(commandFactory.sendVehicleStatus())
                .subscribe(next -> {
                    Log.d("", "Command successfully sent.");
                });
        }
    });
```