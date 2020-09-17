nmap 0.0.0.0/24 --script default

This is a default scan that will scan the network and give you open ports of the hosts that are up as well as any other common useful information.

nmap 0.0.0.0/24 --script vuln

This is a scan that runs scripts on the open ports to find known vulnerabilities. This is extremely helpful for finding where to start off during the exploitation phase.