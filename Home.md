# ******************Project Panacea Documentation******************
#### What is Project Panacea?
Project Panacea is a secure mail client. It secures all emails based on PGP Encryption. It uses 1024-bit RSA
encryption and 138-bit AES encryption system. Communication specific protocols which are used are SMTP, IMAP [not supported fully] and POP3. Emails are stored in a local NoSQL Database4Objects Distribution. For a remote usage, we support a MySQL data-exchange. Contact and group management uses an SQLLite database. Due to performance problems with java, you should not use high amounts of contacts and groups. [This will change in a future release]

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