# Setting Up Exhaustive Search for DSE

To set up for an exhaustive search DSE we need a `dse.dse.json`file

If you are using the [INTO-CPS App](https://github.com/INTO-CPS-Association/into-cps-application) then this file will be generated for you.

Below is an example `dse.dse.json` file.

```jsonc
{
    "algorithm": {
        "type": "exhaustive"
    },
    "objectiveConstraints": [],
    "objectiveDefinitions": {
        "externalScripts": {
            "resultKey": {
                "scriptFile": "script.py",
                "scriptParameters": {
                    "1": "{fmu}.example.x",
                    "2": "{fmu}.example.y"
                }
            }
        },
        "internalFunctions": {
            "internal": {
                "columnID": "{fmu}.example.x",
                "objectiveType": "max",
            }
        }
    },
    "parameterConstraints": [ "not ({fmu}.example.x == {fmu}.example.x)" ],
    "parameters": {
        "{fmu}.example.x": [ 1000, 1500, 2000, 2500, 3000 ],
        "{fmu}.example.y": [ 1000, 1500, 2000, 2500, 3000 ]
    },
    "ranking": {
        "pareto": {
            "resultKey": "-"
        }
    },
    "scenarios": [ "scenario" ]
}
```

Going through this from top to bottom:
- `algorithm`: If the DSE is being started from `Algorithm_selector.py` this is the attribute that will be used to choose which DSE algorithm to use, if the DSE is being called directly from `Algorithm_exhaustive.py` then this attribute is not required
- `objectiveConstraints`: Constraints that the algorithm will apply to the results of the objectives
- `objectiveDefinitions`: Scripts and parameters that will be used to rank each simulation in the DSE
  - `externalScripts`: External scripts contained within the `userMetricScripts` to run to rank the simulation
  - `internalFunctions`: Each will read the result from the given column in the `results.csv` and apply the operator given in `objectiveType`
- `parameterConstraints`: Constraints that must be met before running a simulation, constraints should be valid Python 3 syntax the return a boolean value
- `parameters`: The parameters that will be varied throughout the DSE
- `ranking`: How the simultions will be ranked against each other once the DSE has finsihed
- `scenarios`: Each scenario that the DSE needs to iterate over