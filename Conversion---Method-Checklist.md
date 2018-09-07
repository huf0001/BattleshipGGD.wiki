# Conversion - Method Checklist


The purpose of this page is to serve as a checklist of all sections of code in the VB and C# code, so that we know that all methods in the original VB code have a C# equivalent and nothing has just vanished.

## AIHardPlayer
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Target | Protected class inside AIHardPlayer. | Yes |  | Yes |  |
| ShotAt | Public property in Target. Returns Location. | Yes |  | Yes |  |
| Source | Public property in Target. Returns Location. | Yes |  | Yes |  |
| (unnamed) | Struct/record "constructor"? in Target. | Yes | Declared as "Friend Sub New(parameters)". | Yes | Declared as "internal Target(parameters)". |
| SameRow | Public property in Target. Returns bool. | Yes |  | Yes |  |
| SameColumn | Public property in Target. Returns bool. | Yes |  | Yes |  |
| AIStates | Private enum in AIHardPlayer. | Yes |  | Yes |  |
| AIHardPlayer | Public constructor method for AIHardPlayer. Passes BattleShipsGame parameter to the base class it inherits from. | Yes | Unnamed in VB. | Yes |  |
| GenerateCoords | Protected override void method in AIHardPlayer. | Yes |  | Yes |  |
| TargetCoords | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| SearchCoords | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessShot | Protected override void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessDestroy | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| RemoveShotsAround | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ProcessHit | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| ReOrderTargets | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| MoveToTopOfStack | Private void method in AIHardPlayer. | Yes |  | Yes |  |
| AddTarget | Private void method in AIHardPlayer. | Yes |  | Yes |  |

## AIMediumPlayer
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| AIStates | Private enum. | Yes |  | Yes |  |
| AIMediumPlayer | Public constructor method. | Yes | Unnamed in VB. | Yes |  |
| GenerateCoords | Protected override void method. | Yes |  | Yes |  |
| TargetCoords | Private void method. | Yes |  | Yes |  |
| SearchCoords | Private void method. | Yes |  | Yes |  |
| ProcessShot | Protected override void method. | Yes |  | Yes |  |
| AddTarget | Private void method. | Yes |  | Yes |  |

## AIOption
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| AIOption | Public enum. | Yes |  | Yes |  |

## AIPlayer
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Location | Protected class inside AIPlayer. | Yes |  | Yes |  |
| Row | Public property in Location. Returns int. | Yes |  | Yes |  |
| Column | Public property in Location. Returns int. | Yes |  | Yes |  |
| Location | Public constructor method for Location class. | Yes | Unnamed in VB. | Yes |  |
| (Equals operator) | Public static bool operator redefinition in Location. | Yes | Operator is "=". | Yes | Operator is "==". |
| (Does not equal operator) | Public static bool operator redefinition in Location. | Yes | Operator is "<>". | Yes | Operator is "!=". |
| Equals | Public override method in Location. Returns bool. | No | Wasn't needed in VB. | Yes | Redefines method Equal. Required when redefining "==" and "!=" operators in C#. |
| GetHashCode | Public override method in Location. Returns int. | No | Wasn't needed in VB. | Yes | Redefines method GetHashCode. Required when redefining "==" and "!=" operators in C#. |
| AIPlayer | Public constructor method for AIPlayer. Passes BattleShipsGame parameter to base class it inherits from. | Yes | Unnamed in VB. | Yes |  |
| GenerateCoords | Protected abstract void method in AIPlayer. | Yes |  | Yes |  |
| ProcessShot | Protected abstract void method in AIPlayer. | Yes |  | Yes |  |
| Attack | Public override method in AIPlayer. Returns AttackResult. | Yes |  | Yes |  |
| Delay | Private void method in AIPlayer. | Yes |  | Yes |  |

## AttackResult
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Value | Public property. Returns ResultOfAttack. | Yes |  | Yes |  |
| Ship | Public property. Returns Ship. | Yes |  | Yes |  |
| Text | Public property. Returns string. | Yes |  | Yes |  |
| Row | Public property. Returns int. | Yes |  | Yes |  |
| Column | Public property. Returns int. | Yes |  | Yes |  |
| AttackResult | Public overloaded constructor method for AttackResult. Parameters: ResultOfAttack, string, int, and int. | Yes | Unnamed in VB. | Yes |  |
| AttackResult | Public overloaded constructor method for AttackResult. Parameters: ResultOfAttack, Ship, string, int, and int. | Yes | Unnamed in VB. | Yes |  |
| ToString | Public override method. Returns string. | Yes |  | Yes |  |

## BattleShipsGame
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| AttackCompletedHandler | Public void delegate. | Yes |  | Yes |  |
| Player | Public property. Returns Player. | Yes |  | Yes |  |
| AddDeployedPlayer | Public void method. | Yes |  | Yes |  |
| CompleteDeployment | Private void method. | Yes |  | Yes |  |
| Shoot | Public method. Returns AttackResult. | Yes |  | Yes |  |

## DeploymentController
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| HandleDeploymentInput | Public static void method. | Yes |  | Yes |  |
| DoDeployClick | Private static void method. | Yes |  | Yes |  |
| DrawDeployment | Public static void method. | Yes |  | Yes |  |
| GetShipMouseIsOver | Public static method. Returns ShipName. | Yes |  | Yes |  |

## Direction
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Direction | Public enum. | Yes |  | Yes |  |

## DiscoveryController
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| HandleDiscoveryInput | Public static void method. | Yes |  | Yes |  |
| DoAttack | Private static void method. | Yes |  | Yes |  |
| DrawDiscovery | Public static void method. | Yes |  | Yes |  |

## EndingGameController
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| DrawEndOfGame | Public static void method. | Yes |  | Yes |  |
| HandleEndOfGameInput | Public static void method. | Yes |  | Yes |  |

## GameController
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| CurrentState | Public static property. Returns GameState. | Yes |  | Yes |  |
| Player | Public static property. Returns Player. | Yes |  | Yes |  |
| ComputerPlayer | Public static property. Returns ComputerPlayer. | Yes |  | Yes |  |
| GameController | Static controller method for GameController. | Yes |  | Yes |  |
| StartGame | Public static void method. | Yes |  | Yes |  |
| EndGame | Private static void method. | Yes |  | Yes |  |
| GridChanged | Private static void method. | Yes |  | Yes |  |
| PlayHitSequence | Private static void method. | Yes |  | Yes |  |
| PlayMissSequence | Private static void method. | Yes |  | Yes |  |
| AttackCompleted | Private static void method. | Yes |  | Yes |  |
| EndDeployment | Public static void method. | Yes |  | Yes |  |
| Attack | Public static void method. | Yes |  | Yes |  |
| AIAttack | Private static void method. | Yes |  | Yes |  |
| CheckAttackResult | Private static void method. | Yes |  | Yes |  |
| HandleUserInput | Public static void method. | Yes |  | Yes |  |
| DrawScreen | Public static void method. | Yes |  | Yes |  |
| AddNewState | Public static void method. | Yes |  | Yes |  |
| SwitchState | Public static void method. | Yes |  | Yes |  |
| EndCurrentState | Public static void method. | Yes |  | Yes |  |
| SetDifficulty | Public static void method. | Yes |  | Yes |  |

## GameLogic
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| Main | Public static void method. | Yes |  | Yes |  |

## GameResources
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| LoadFonts | Private static void method. | Yes |  | Yes |  |
| LoadImages | Private static void method. | Yes |  | Yes |  |
| LoadSounds | Private static void method. | Yes |  | Yes |  |
| LoadMusic | Private static void method. | Yes |  | Yes |  |
| GameFont | Public static method. Returns Font. | Yes |  | Yes |  |
| GameImage | Public static method. Returns Bitmap. | Yes |  | Yes |  |
| GameSound | Public static method. Returns SoundEffect. | Yes |  | Yes |  |
| GameMusic | Public static method. Returns Music. | Yes |  | Yes |  |
| LoadResources | Public static void method. | Yes |  | Yes |  |
| ShowLoadingScreen | Private static void method. | Yes |  | Yes |  |
| PlaySwinGameIntro | Private static void method. | Yes |  | Yes |  |
| ShowMessage | Private static void method. | Yes |  | Yes |  |
| EndLoadingScreen | Private static void method. | Yes |  | Yes |  |
| NewFont | Private static void method. | Yes |  | Yes |  |
| NewIamge | Private static void method. | Yes |  | Yes |  |
| NewTransparentColorImage | Private static void method. | Yes |  | Yes |  |
| NewTransparentColourImage | Private static void method. | Yes |  | Yes |  |
| NewSound | Private static void method. | Yes |  | Yes |  |
| NewMusic | Private static void method. | Yes |  | Yes |  |
| FreeFonts | Private static void method. | Yes |  | Yes |  |
| FreeImages | Private static void method. | Yes |  | Yes |  |
| FreeSounds | Private static void method. | Yes |  | Yes |  |
| FreeMusic | Private static void method. | Yes |  | Yes |  |
| FreeResources | Private static void method. | Yes |  | Yes |  |
## GameState
| Section | Description | Present in VB? | Comments | Present in C#? | Comments |
| :--- |:---|:---|:--- |:---|:---|
| LoadFonts | Private static void method. | Yes |  | Yes |  |