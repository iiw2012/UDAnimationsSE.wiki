## General Information
This repository is an animation addon for Unforgiving Devices (see https://github.com/IHateMyKite/UnforgivingDevices).

It can be considered an example, according to which an addon with animations for UD should be organized. The addon should consist of three parts:
1. Animation files:
   1. Made specifically for using in UD situations.
   1. Or animations from existing animation packages (eg SLAL Animation Packs), then they do not need to be included in the project.
1. FNIS benaviour file(s), which is created from existing animation files using FNIS Tools Fore Modders (SE and LE versions).
1. JSON file(s) with animations definition to use in UD.

## JSON File Format
### Example
```
{
     "conditions": {                                                     Conditions that determine whether the file should be used
         "mod": "<mod name>",                                            To check if game has loaded mod
         "json": "<path to json file>"                                   To check if game folder has specified json file. Path should be relative to "SKSE\Plugins\StorageUtilData" folder
     },
     "paired": {                                                         Animation type
         "zad_DeviousArmCuffs" : [                                       Animation keyword (device keyword or any other string like "horny" to define animation)
             {
                 "A1" : {
                     "animation" : "<animation event>",                  Animation event
                     "reqConstraints" : 0,                               Required constraints for the first actor (animation shouldn't be picked if actor doesn't have all required constraints)
                     "optConstraints" : 0                                Optional constraints for the first actor (animation shouldn't be picked if actor has constraints not defined by this bit-mask)
                 },
                 "A2" : [                                                Array with variants
                     {
                         "animation" : "<animation event variant 1>",        Variant for specified actor's constraints
                         "reqConstraints" : 256,                             Required constraints for the second actor (animation shouldn't be picked if actor doesn't have all required constraints)
                         "optConstraints" : 0                                Optional constraints for the second actor (animation shouldn't be picked if actor has constraints not defined by this bit-mask)
                    },
                     {
                         "animation" : "<animation event variant 2>",        Variant for specified actor's constraints
                         "reqConstraints" : 512,                             Required constraints for the second actor (animation shouldn't be picked if actor doesn't have all required constraints)
                         "optConstraints" : 0                                Optional constraints for the second actor (animation shouldn't be picked if actor has constraints not defined by this bit-mask)
                     }
                 ],
                 "lewd" : 0,                                             Rate of lewdiness
                 "aggressive" : 1,                                       Rate of aggressiveness (from akHelper towards akActor). Could be negative
                 "forced" : true                                         First forced animation will be the only animation in result array. Used to test animation in game with forceReloadFiles = true and enableForcedFlag = true
             },
             ...
         ], 
         ...
     }
 }
```
### Descriptions of Objects

| Object path                         |  Type       | Description |
| --------------------------------------- | ----------- | ----------- |
| `conditions`                      | Object      |  |
| `conditions.mod`                  | String      |  |
| `conditions.json`                 | String      |  |
| `solo`                            | Object      |  |
| `solo.<zad_DeviousDevice>`        | Object[]    | See **paired.<zad_DeviousDevice>** |
| `solo.horny`                      | Object[]    |  |
| `solo.edged`                      | Object[]    |  |
| `solo.orgasm`                     | Object[]    |  |
| `paired`                          | Object      |  |
| `paired.<zad_DeviousDevice>`      | Object[]    |  |
| `paired.<zad_DeviousDevice>[].A1` | Object or Object[]    |  |
| `paired.<zad_DeviousDevice>[].A1[].animation` | String or String[]    |  |
| `paired.<zad_DeviousDevice>[].A1[].isSequence` | Boolean  |  |
| `paired.<zad_DeviousDevice>[].A1[].reqContraints` | Integer |  |
| `paired.<zad_DeviousDevice>[].A1[].optContraints` | Integer  |  |
| `paired.<zad_DeviousDevice>[].A2` | Object or Object[]    |  |
| `paired.<zad_DeviousDevice>[].A2[].animation` | String or String[]    |  |
| `paired.<zad_DeviousDevice>[].A2[].isSequence` | Boolean  |  |
| `paired.<zad_DeviousDevice>[].A2[].reqContraints` | Integer |  |
| `paired.<zad_DeviousDevice>[].A2[].optContraints` | Integer  |  |
| `paired.<zad_DeviousDevice>[].lewd` | Object or Object[]    |  |
| `paired.<zad_DeviousDevice>[].aggressive` | Object or Object[]    |  |
| `paired.<zad_DeviousDevice>[].forced` | Object or Object[]    |  |

## Using VBA to generate JSON

Due to the cumbersome file syntax, it is difficult to format them manually. To facilitate this task, an Excel file has been created with VBA functions that export a table content to JSON (see https://github.com/iiw2012/UDAnimationsSE/blob/main/doc/UD%20Paired%20Struggle.xls).

