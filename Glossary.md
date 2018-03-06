
### app id
An **app id** is a series of bytes (usually displayed as hex string) uniquely identifying an application (e.g. My Android App, My iOS App) which uses the access sdk.
### device serial number
A **device serial number** is a series of bytes (usually displayed as hex string) uniquely identifying an installed application on a device.
### device certificate
A **device certificate** is a series of bytes (usually displayed as hex string) issued by a certificate authority which grants a device access to certain operations. The certificate includes the device serial number, the public key of the device, the issuer name and a signature. It is signed by an authorized issuer.
### access certificate pair
An **access certificate pair** is a pair of access certificates. These pairs usually consists of a **device** access certificate and a **vehicle** access certificate. These certificates are needed to establish a communication between two bluetooth devices.
### key pair
A key pair consists of a public and a private key. All messages encrypted with the private key can only be decrypted with the public key and vice versa. The public key can be made available to third parties, while the private key must under all circumstances be kept private.
### identity
An identity consists of a keypair and a device serial. If these things are known, the device certificate can always be reissued and e.g. a user can take his identity from one device to another.
