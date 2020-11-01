First step to using John the Ripper, you need to get the /etc/passwd and /etc/shadow files onto your local computer from the system you are trying to crack the passwords for. 

When you get both of those files, as root run these two lines of commands

#umask 077

#unshadow /etc/passwd /etc/shadow > mypasswd

Make sure that you use John as root as well or else it will not recognize john as a command on the kali box given to us.

#john mypasswd

This is a simple crack and you will likely get a few weaker passwords with this method. It will go on indefinitely, though, trying to crack the more complex passwords.