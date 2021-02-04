# Setting up Genetic Algorithm DSE

This page will outline how to create the .dse.json file for a GA based DSE

# INTO-CPS App

Currently there is no support for the new GA based DSE directly within the App, however, support for this will be added soon

# Manually

An example .dse.json file setup is shown below:

```jsonc
{
    "algorithm": {
        "type": "genetic"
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
        "{fmu}.example.x": [ 1000, 3000 ],
        "{fmu}.example.y": [ 1000, 3000 ]
    },
    "geneticArguments":
    {
        "popSize": 4,
        "scenario": "nGens",
        "maxGenerations": 5,
        "useRawRanking": true,
        "selectionFunction": "TournamentMin",
        "selectionFunctionArgs": [0, 3],
        "mutationChance": 0.2,
        "scaleMutation": true,
        "rankingFunctionArgs": [false, "equationResult"],
        "elitismKeep": 0.1
    },
    "ranking": {
        "pareto": {
            "resultKey": "-"
        }
    },
    "scenarios": [ "scenario" ]
}
```

This setup is essentially the same as the setup for an [exhaustive DSE](https://github.com/INTO-CPS-Association/dse_scripts/wiki/Setting-Up-Exhaustive-Search-DSE).

The important details of this setup are ensuring the algorithm type is set to `"genetic"` othereise the `Algorithm_selector` will default to an exhaustive search.

The parameters passed in this setup should be a range between two numbers. This range will be used to create the first generation of organisms so please ensure that it is large enough to cover a good section of the search space.

Finally we have the `"geneticArguments"` section and this is where you can specfy how the algorithm will act. A large number of these parameters are optinal and it is also possible to implement your own custom functions for a large number of the options, this is covered in the [adding custom operations to the ga]() section of the wiki.

Below is a table of all the possible options:

Json Option | Optional | Default Value | Possible Values | Description
-|-|-|-|-
`popSize` | False | N/A | Natural number (sans 0) | The population size for each generation 
`scenario` | False | N/A | `nGens`, `convergence`, `fitness` | The world to use
`maxGenerations` | False | N/A | Natural numbers (sans 0) | The maximum number of generations to run (in the case `nGens` is selected this is the number of gernetions that will be run)
`scenarioArgs` | If `nGens` is selected | N/A | See: [scenarioArgs](#scenarioArgs) | Arguments to use for scenario
`useRawRanknig` | True | False | boolean value | Should the raw ranking be used when ranking organisms
`rankingFunctionArgs` | False | [True, string] | Array starting with boolean value and then a string | Arguments to pass to ranking function, the first argument is the if higher fitnesses are better, the second value is the key to look for in the objectives.json file to use as the ranking
`selectionFunction` | True | Ranked | `Ranked`, `RandomSelection`, `RouletteWheel`, `TournamentMax`, `TournamentMin` | Which selection function should be used. ***Note*: `useRawRanking` must be False when using `Ranked` selection`**
`selectionFunctionArgs`| True | [] | See: | Arguments to pass to the selection function
`crossingFunction` | True | SBX | `SBX`, `BLX`, `UniformCrossing`, `NPointCrossing` | The crossing function to use
`crossingFuncitonArgs` | True | [] | See: [crossingFuncitonArgs](#crossingFuncitonArgs) | Arguments to pass to the crossing function
`mutationFunction` | True | MutateRelNormal | `MutateRelNormal`, `MutateAbsNormal` | Mutation function to use
`mutationChance` | True | 0.2 | Positive number | Probability of mutation
`scaleMutation` | True | True | boolean value | Should the mutation probability scale with generation number
`mutationFunctionArgs` | True | [] | See: [mutationFunctionArgs](#mutationFunctionArgs) | Arguments to pass to mutation function
`elitismKeep` | True | 0.1 | 0-1 | Percentage of best organisms to keep between generations
`diversityFunction` | True | EulerDistance | `EulerDistance`, `None` | Function to use for diversity control (`None` disables diversity control)
`diversityFunctionArgs` | True | [] | See: [diversityFunctionArgs](#diversityFunctionArgs) | Arguments to pass to the diversity function

Each of the arguments are context sensitve and thus relevant options are shown below in the format:
- \<Option Selected\> - \<argumets\>

## scenarioArgs
- nGens - N/A
- convergence - This will be an array of [deviation, convergence generations] with datatypes [Postive number, Natural number (sans 0)]
- fitness - This will be an array of [fitness threashold, percentage] with datatypes [Any number, 0-1]

## crossingFuncitonArgs
nPairs is the number of offspring each operation should produce, if nPairs is 0 or less then the number of organisms will remain the same
- Ranked - [nPairs] with datatype [Natural number]
- RandomSelection - [nPairs] with datatype [Natural number (default: 0)]
- RouletteWheel - [nPairs, minimise fitness] with datatypes [Natural number (default: 0), boolean value (default: False)]
- TournamentMin/TournamentMax - [nPairs, tounament size] with datatypes [Natural number (default: 0), Natural number (default: 2)]

## mutationFunctionArgs
- UniformCrossing - N/A
- SBX - [eta] with datatypes [Positive number (default: 2)]
- BLX - [alpha] with datatypes [Positive number (default: 0.5)]
- NPointCrossing - [nCrossingPoints] with data types [Natural number (sans 0) and less than or equal to the number of DSE parameters]

## diversityFunctionArgs
- None - N/A
- EulerDistance - [high, low] with datatypes [Positive number, Positive number] where high >= low