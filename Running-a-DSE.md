# Running a DSE

Once a DSE JSON file has been created the DSE scripts can be run either through the INTO-CPS app or directly via the command line.

# Through the INTO-CPS App

This is a very simple process.

First, you must ensure that the Co-Simulation Engine is running. If it is not running you will see a red box informing you of this and a button to launch the engine.

Once the engine has started the simulate button should be available. Once this button is pressed the DSE will then begin.

# Manually via Comand Line

Assuming that you have a setup a DSE as per [here](https://github.com/INTO-CPS-Association/dse_scripts/wiki/Setting-Up-Exhaustive-Search-DSE) or [here](https://github.com/INTO-CPS-Association/dse_scripts/wiki/Setting-Up-Genetic-Algorithm-DSE) then we can run the DSE through the command:

`python <path to script>\Algorithm_selector <base project path> <.dse.json path relative to base path> <coe.json path relative to base path>`

***Note*: You must start the Maestro Co-Simulation Engine before starting the DSE scripts**

A concrete example of this command is given below with the assumed directory structure:

`python Algroithm_selector C:\INTOProjects\TestProject\ DSEs\new-dse\new-dse.dse.json Multi-models\mm-new\co-sim\coe.json`

```
C:
└── INTOProjects
    └── TestProject
        ├── DSEs
        │   └── new-dse
        │       └── new-dse.dse.json
        ├── FMUs
        │   └── <.fmu files>
        ├── Multi-models
        │   └── mm-new
        │       ├── co-sim
        │       |   └── coe.json
        │       └── mm.json
        └── userMetricScripts (optional)
```