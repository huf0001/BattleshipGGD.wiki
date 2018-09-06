# Conversion - Method Checklist


The purpose of this page is to serve as a checklist of all sections of code in the VB and C# code, so that we know that all methods in the original VB code have a C# equivalent and nothing has just vanished.

## AIHardPlayer

| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Target | Protected class inside AIPlayer. | Yes |  | Yes |  |
| ShotAt | Public property in Target. Returns Location. | Yes |  | Yes |  |
| Source | Public property in Target. Returns Location. | Yes |  | Yes |  |
| (unnamed) | Struct/record "constructor"? in Target. | Yes | Declared as "Friend Sub New(parameters)". | Yes | Declared as "internal Target(parameters)" |
| SameRow | Public property in Target. Returns bool. | Yes |  | Yes |  |
| SameColumn | Public property in Target. Returns bool. | Yes |  | Yes |  |
| AIStates | Private enum in AIHardPlayer. | Yes |  | Yes |  |
| (Constructor) | Unnamed public method? in AIPlayer. | Yes | Passes BattleShipsGame parameter to MyBase.New(). | Yes | More clearly a constructor; passes BattleShipsGame parameter to the base class it inherits from. |
| GenerateCoords | Protected override void method in AIHardPlayer. | Yes |  | Yes |  |
| TargetCoords | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| SearchCoords | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessShot | Protected override void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessDestroy | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| RemoveShotsAround | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessHit | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ReOrderTargets | Private method in AIHardPlayer. | Yes |  | Yes |  |
| MoveToTopOfStack | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| AddTarget | Private void method in AIHardPlayer. | Yes |  | Yes |  |