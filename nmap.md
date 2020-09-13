nmap can help you find out what ports are active on a server that you are able to speak to. 

The default scan is able to attempt to communicate with a lot of common ports like 22, 443, 80, 8080, and much more. It sends a lot of different types of packets to test to see what ports are open.

Default nmap Scan: nmap 0.0.0.0

The TCP Connect scan tries to connect with a bunch of different ports via TCP connection to see if they are open.

TCP Connect Scan: nmap 0.0.0.0 -sS

The TCP Fin scan does the same thing as the TCP connect scan accept the TCP packets are all set with FIN flags causing responses from the server to be RST flagged.

TCP FIN Scan: nmap 0.0.0.0 -sF

Useful Tip: To scan IP's that are seen as down use -Pn to have nmap scan them (#nmap 0.0.0.0 -Pn)