How to use cewl

#cewl [URL] -w [list.txt]

How to use rsmangler

#rsmangler -f [input list.txt] -o [output list.txt] -p --min [min number of digits for password] --max [maximum number of digits for password]

Medusa syntax (For HTTP password guessing)

#medusa -h [host ip address] -u [username] -P [rsmanglerpasswordlist.txt] -M http

Hydra syntax (For SSH password guessing)

#hydra -l [username] -P [rsmanglerpasswordlist.txt] ssh://[ip address]

