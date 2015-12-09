This script was made to use with Python v3.

To use it just run the automounter.py with python 3.*

# Optional arguments are:
### URL
Set URL to http://www.vg.no:  
`python3.4 automounter.py -u http://www.vg.no`
### Time to sleep after unsuccesfull connection
Sleep 5 seconds:  
`python3.4 automounter.py -t 5`
### Time to sleep after succesfull connection (in minutes)
Sleep 3 minutes:  
`python3.4 automounter.py -s 3`
### How long to wait until time will be added (in minutes)
Sleep 2 minutes:  
`python3.4 automounter.py -a 2`
### Time to add
Sleep 5 minutes:  
`python3.4 automounter.py -T 5`

### Run on startup
I have added this script in my ~/.profile like this:  
`python3.4 ~/Development/python/automount-sshfs/automounter.py -m /home/arivarton/Development/UMG/ -U arivarto -M /home/arivarto/public_html/ -f arivarton.com &`