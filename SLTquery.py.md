# Feature
Find ExecBlock entries in the Web Shift Log.

# Usage
```
python ~/AMAPOLA/SLTquery.py -s [SB code] -b [Subject] -n [Project Name] -d [days]

Options: 
    -h, --help    show this help
    -s            Scheduling Block Code (e.g. PSO_Grid)
    -b            Subject (e.g. baseline)
    -n            Project Name (e.g. Per Source Grid Monitoring)
    -d            Days to look back, default = 4

e.g. python ~/AMAPOLA/SLTquery.py -d 10 -n Grid_ > UID/UIDList
```
This example finds ExecBlocks with a SB name contains 'Grid_' executed in recent 10 days, and record entries in UID/UIDList.

