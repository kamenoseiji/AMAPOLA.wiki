# Feature
If you already have a measurement set (MS) generated from an ASDM at a working directory, run checkGridSurvey.py.

# Usage
```
casa -c ~/AMAPOLA/checkGridSurvey -u [ExecBlock UID] -a [antennas to flag] -s [spw ID] -c [scan List]

Options: 
    -h, --help    show this help
    -u            ExecBlock UID
    -a            antennas to flag out, separated by a comma without space
    -A            force a priori (SEFD) calibration, if specified. i.e. omit flux scaling using solar system objects.
    -Q            use initial (Q, U) model from AMAPOLA database
    -U            (u, v) limit in [m], default = 5000
    -c            specify scan number to refer XY phase, default is the best scan referring AMAPOLA database
    -X            force XY sign (1 or -1)
    -m            save residual map in PDF
    -R            specify the reference antenna, default is the antenna with the shortest baseline
    -T            turn Tsys digital correction ON

e.g. casa -c ~/AMAPOLA/checkGridSurvey -u uid___A002_X13e5a87_X34eb -a CM01,PM02 -m
```