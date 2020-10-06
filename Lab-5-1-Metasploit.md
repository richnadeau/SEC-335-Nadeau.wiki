Starting Metasploit

#sudo service postgresql start

#sudo msfdb init

#msfconsole

Adding/Switching Workspaces

Adding Workspace: #workspace -a [name]

Switching Workspace: #workspace [name]

Listing All Workspaces: #workspace

Doing an NMAP in workspace using metasploit

#db_nmap [ip address]

Displaying hosts: #hosts

Displaying services on hosts: #services

Searching for module: #search [name]

Select module: #use [name or number of latest search]

Show options for module: #options

Change options for module: #set [option name] [value]