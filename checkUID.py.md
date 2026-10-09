# Feature
A wrapper script to run checkGridSurvey.py. This script has functionality to perform AMAPOLA data reduction for multiple ExecBlock as
1. Reads list of ExecBlocks recorded in UID/UIDList
2. Download ASDMs from the ALMA archive
3. Generate measurement sets (MSs)
4. Concatenate multiple MSs which shares the same Array number and observing band
5. Run checkGridSurvey.py
6. Split reduction the log file for individual EB
7. Run AMAPOLA2SC.py to ingest polarization degree and angle into the source catalogue
8. Put the log file on https://www.alma.cl/~skameno/Grid/Stokes/

# Usage
```
casa -c ~/AMAPOLA/checkUID.py

No Option
```

# Requirements
- Working directory with subdirectories:
* UID/   : to store ASDMs and UIDList
* PDF/   : to store PDF plots
* LOG/   : to store reduction log files
* NPY/   : to store numpy array files

- Accessibility with privileges to the ALMA archival system and the calibrator source catalogue