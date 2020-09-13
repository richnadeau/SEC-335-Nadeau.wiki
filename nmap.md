nmap can help you find out what ports are active on a server that you are able to speak to. 

The default scan is able to attempt to communicate with a lot of common ports like 22, 443, 80, 8080, and much more. It sends a lot of different types of packets to test to see what ports are open.

Default nmap Scan: #nmap 0.0.0.0

The TCP Connect scan tries to connect with a bunch of different ports via TCP connection to see if they are open.

TCP Connect Scan: #nmap 0.0.0.0 -sT

The TCP Fin scan does the same thing as the TCP connect scan accept the TCP packets are all set with FIN flags causing responses from the server to be RST flagged.

TCP FIN Scan: #nmap 0.0.0.0 -sF

Useful Tip: To scan IP's that are seen as down use -Pn to have nmap scan them (#nmap 0.0.0.0 -Pn)

OS Scan for nmap: #nmap 0.0.0.0 -O

How to use -iL: make a document with a list of IPs that you would like to scan in it. After that you can right nmap commands like this: #nmap -iL [document location] -sS -Pn -T3

This will run nmap scan on all IPs listed in that document with all other switches included in the command.

Different Intensity of Scans: -T0 slowest scan undetectable, -T1 little faster barely detectable, -T2 normal speed and normal detectable, -T3 Parallel Scan little speedier scan, -T4 Fast Scan easier to be detectable, -T5 insanely fast but insanely loud and detectable

-p to select specific ports to scan for (This example will scan only port 80 on ip): #nmap 0.0.0.0 -p80

-sV performs service detection on IPs given: nmap 0.0.0.0 -sV