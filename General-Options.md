# General Options

This page details options that are common to both exhaustive and genetic algorithm approaches to DSE.

Options specific to each type of DSE are covered in their respective setup pages.

# DSE Scripts
This section details the parameters for `Algorithm_selector`, `Algorithm_exhaustive`, and `Algorithm_genetic` scripts.

## Required Command Line Arguments

- `projectpath`: This is the root path of the project
- `dsepath`: This is the .dse.json file that the DSE will be run from
- `coepath`: This is the coe.json that contains the simulation setup

The directory structure expected is:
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
        │       └── co-sim
        │           └── coe.json
        └── userMetricScripts (optional)
```

In this example the values for each of the required parameters would be:
- `projectpath`: `C:\INTOProjects\TestProject\`
- `dsepath`: `DSEs\new-dse\new-dse.dse.json`
- `coepath`: `Multi-models\mm-new\co-sim\coe.json`

Information on how to set up the json files is in [Setting Up Exhaustive Search DSE](https://github.com/INTO-CPS-Association/dse_scripts/wiki/Setting-Up-Exhaustive-Search-DSE) and [Setting Up Genetic Algorithm DSE](https://github.com/INTO-CPS-Association/dse_scripts/wiki/Setting-Up-Genetic-Algorithm-DSE).

## Optional Command Line Arguments

- `help`: Display help information
- `t`: Number of threads to use, default `1` **Please note this is currently an experimental feature and may cause simulations to fail**
- `noCSV`: do not generate CSV result file, default `false`
- `noHTML`: do not generate HTML result file, default `false`
- `u`: URL to COE, default `http://localhost`
- `p`: Port for COE, default `8082`
- `d`: Debug output, default `false`

# COE Handler
This is the script that sends COE's to the Maestro simulation engine

## Requried Parameters
- `simulationPath`: Path to the COE simualtion folder
- `startTime`: Time to start the simulation
- `endTime`: Time to stop the simulation

## Optional Parameters
- `u`: URL to COE, default `http://localhost`
- `p`: Port for COE, default `8082`
- `d`: Debug output, default `false`

# Objective Simple
Compares simulation results with a simple objective

## Required Parameters
- `simFolder`: Full path to the simulation folder
- `colId`: Name of the column
- `objType`: Type of objective
- `objName`: Name of objective

## Optional Paramters
- `d`: Debug output, default `false`

# Output CSV/HTML
Takes results of ranked simulation and creates a HTML/CSV file from that

## Required Parameters
- `resultsPath`: Full Path to the results file

# Ranking Pareto
Creates a pareto ranking json from the simulations

## Required Parameters
- `dsePath`: Full path to the DSE results folder
- `dseConfigPath`: Path to the .dse.json file
- `resultsPath`: Path to json file with containing results

## Optional Parameters
- `d`: Debug output, default `false`