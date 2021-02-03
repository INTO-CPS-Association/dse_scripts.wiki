# How to Create a Custom Operation for GA

It may sometimes be naseberry to create your own operators for the GA. If that is the case then they should follow the expected signatures outlined below.

Operation | Expected Signature
-|-
Selection | `(rankedOrganisms: list[(json, float, float)], nPairs: int = 0, *args) -> list[list[json]]`
Crossing | `(p1: json, p2: json, *args) -> json`
Mutation | `(mutationProbability: float, originalValue: float, *args) -> float`
Diversity | `(rankedOrganisms: list[(any, float, float)], highToLow: boolean=True, **kwargs) -> list[json]`

To use your custom function simply write its name in the appropriate place in the DSE config.
For example if we have `MyAwsomeFunction` as a new crossing operator in the `Crossings.py` script
```python
def MyAwsomeFunction(p1, p2):
    print("Using my awsome function!")
    return UniformCrossing(p1, p2)
```

To use this in a DSE we would set the .dse.json as shown below
```jsonc
"geneticArguments":
{
    "crossingFunction": "MyAwsomeFunction"
}
```