 ## cisco network project 

 ## Description
This project clearly explain how to connect basic switches and routers and adding acls using packet tracer.

 ##Steps

1.	ASA Deployment 
	
Place an ASA 5505 in Packet Tracer.
Configure hostname, enable secret, and console password.
Set up three interfaces:
Inside: 192.168.1.1/24
Outside: 203.0.113.1/24
Management: 192.168.99.1/24
Save configuration.

2.	Basic Connectivity 

Connect three PCs to the inside network via a switch.
Assign each PC an IP in 192.168.1.0/24 and gateway 192.168.1.1.
Add a router as the Internet (203.0.113.254/24) and configure static routes.
Verify ping from PCs to router and vice vers

3.	Simple Access Rule 

Create an ACL on the inside interface to allow only HTTP (port 80) to the Internet.
Apply the ACL and test by attempting HTTP and FTP (port 21) from a PC.


