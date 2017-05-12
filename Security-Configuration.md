## Project Panacea

The Security-Config contains basic information about Key Store. It also provides a service to generate a pair of RSA keys. For more information about the implementation see the Javadoc of the Keyfactory class and also take a look at the BouncyCastle(r) Library we used in our software.

### General

* Key Directory serves as the ROOT directory of the Key Store. The private Key setting will determine which key that will be used to decrypt and sign an email.

### Key-Management

* Key Management provides a service to generate a pair of RSA keys. Both private and public key will be written into two separate files, specified in the General setting. The public key will have ```.pub``` extension.
	
* Passphrase has to be provided in order for AES encryption to work properly.

### Key-Storage
* Key Store lists all public keys that are registered to ProjectPanacea. To add a new public key, a username (email address) and public key file must be provided.

Project Panacea stores your email data in a NoSQL database. To do so Project Panacea needs read and write access to its folder location. We do not send/gather any personal information with our software!