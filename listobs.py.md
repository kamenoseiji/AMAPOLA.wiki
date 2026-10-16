# Feature
Convert an ASDM to a MS and generate a listobs file.

# Usage
```
casa -c ~/AMAPOLA/listobs.py -u [ExecBlock UID]

Options: 
    -h, --help    show this help
    -u            EB UID  (e.g. uid___A002_X10dadb6_X18e6)
```
This requires an ASDM (e.g. uid___A002_X10dadb6_X18e6) at the working directory and generates a MS (e.g. uid___A002_X10dadb6_X18e6.ms) and a listobs file (e.g. uid___A002_X10dadb6_X18e6.listobs).
