# ******************Project Panacea Documentation******************
![](http://img5.fotos-hochladen.net/uploads/ppcalg6q9htkwd.png)
#### What is Project Panacea?
Project Panacea is a safe, minimalistic and open source email client from the eProtectioneers Team. Project Panacea has been created with simplicity and safety in mind. Therefore we focused on a minimalistic user interface and simple functions. You won't have to worry about settings and other time-consuming things. By encrypting your data with the highest security standards and algorithms we can ensure the maximum protection for every user. We accomplish this goal by using a PGP encryption. (Provided by the Bouncy Castle Library). The used email protocols for the data exchange are SMTP, IMAP [not supported fully] and POP3. Emails are stored in a local NoSQL Database4Objects Distribution. For a remote usage, we support a MySQL interface. Contact and group management uses an SQLLite database. Due to performance problems with java, you should not use high amounts of contacts and groups. [This will change in a future release]

#### External Library's and 3rd Party Products
`````````
	Bouncy Castle (BCPROV)
	Database4Objects (DB4o)
	Java Sun Mail (dsn, imap, pop3,smtp)
	JUnit (JUNIT Test Suite)
	Oracle Java Mail (Mail-API)
	Miglayout (Swing Layout Manager)
	MySQL DB Driver (JDBC)
`````````