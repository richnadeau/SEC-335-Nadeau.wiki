Starting Nessus

#sudo systemctl start nessusd

Connect to Nessus on browser @ 127.0.0.1:8834

To do a scan follow the steps below

Policies>New>Advanced Scan

Name the Scan

Click on Discovery and uncheck Test the local host under host discovery. Go and review options for Port Scanning and Service Discovery Select TCP and UDP

The default for Assessment and review options is fine

For plugins disable all local security check plugins (those are for if you can log into the server)

Save the policy and go to scans to create a new scan with this policy you just made. From there you can set hosts to a network sweep or specific hosts on the network. Then you can name and launch the scan and wait for results! This will tell you all the vulnerabilities Nessus could find ranging from critical to low/informational.