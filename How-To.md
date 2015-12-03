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
### How long to wait until time will be added
### Time to add

for i in range(len(sys.argv)):
  # if url is set
    if sys.argv[i] == "-u":
        url = sys.argv[i + 1]
    # if timeToSleep is set
    elif sys.argv[i] == "-t":
        timeToSleep = sys.argv[i + 1]
    # Time to sleep after succesfull connection
    elif sys.argv[i] == "-s":
        timeToSleepSuccesfull = sys.argv[i + 1]
    # Minutes to wait until sleep timer gets set higher
    elif sys.argv[i] == "-a":
        addTime = sys.argv[i + 1]
    # *Minutes* to sleep after the addition has been set
    elif sys.argv[i] == "-T":
        timeToAdd = sys.argv[i + 1]
    # Where the share should be mounted to
    elif sys.argv[i] == "-m":
        mountTo = sys.argv[i + 1]
    # Where the share will be mounted from
    elif sys.argv[i] == "-M":
        mountFrom = sys.argv[i + 1]
    # Where the share will be mounted from
    elif sys.argv[i] == "-U":
        userName = sys.argv[i + 1]
    # Where the share will be mounted from
    elif sys.argv[i] == "-f":
        fileShare = sys.argv[i + 1]