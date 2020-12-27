<a href="https://github.com/chromealex/ecs"><img src="https://github.com/chromealex/ecs/blob/master/Docs/Logo.png" width="300px" height="150px" align="left" /></a>

<div><h4>ME.ECS - it's ECS implementation for Unity Engine with full state automatic rollbacks. In general ME.ECS could be used for multiplayer real-time strategy games (or any tcp-based) because of Network support out of the box with automatic rollbacks. You can set up tick time for your game and ME.ECS will store your state and automatically sync game instances using minimum traffic (just user RPC calls, no full game sync required).</h4></div>

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](https://github.com/chromealex/ecs/blob/master/LICENSE)

## Example Repository
https://github.com/chromealex/ecs.example

## Submodule Repository
https://github.com/chromealex/ecs-submodule

## Glossary
| Link | Description |
| ------ | ----- |
| [Video Tutorials](Video-Tutorials) | Here are some links to youtube channel which shows how to use some features |
| [Classes](Manual-Classes) | All classes and structures used in ME.ECS |
| [Deterministic Operations](Manual-Deterministic) | Deterministic Operations like Random and GetHashCode in collections |
| [Default Modules](DefaultModules) | Describe default modules included in ME.ECS by default |
| [Create World](Manual-CreatingWorld) | Describe how to create new world and set up your empty project |
| [Create Feature](Manual-CreatingFeature) | How to create new feature |
| [Create System](Manual-CreatingSystems) | How to create new system |
| [Create Module](Manual-CreatingModules) | How to create new module |
| [Create Entity](Manual-CreatingEntities) | How to create new entity |
| [Create Component](Manual-CreatingComponents) | How to create new component |
| [Create Filter](Manual-CreatingFilters) | How to create new filter |
| [Create Marker](Manual-CreatingMarkers) | How to create new marker |
| [Register Prefabs](Manual-RegisteringPrefabs) | How to register prefab in ME.ECS |
| [Instantiate View](Manual-InstantiatingViews) | How to instantiate view from previously registered prefab |
| [Update Views](Manual-UpdatingViews) | How to update views with entity data |
| [Send User Input](Manual-SendingUserInputToWorld) | How to send user inputs to systems |
| [Send UI Events](Manual-SendingUIEventsToWorld) | How to send events from UI to systems |
| [Receive User Input](Manual-ReceivingUserInputInWorld) | How to receive markers in systems |
| [Send and Receive RPC Calls](Manual-SendingAndReceivingRPCCalls) | How to register object in **NetworkModule**, send and receive RPC packages |
| [Defines](Defines) | Define usage |
| [Data Configs](DataConfig-Readme) | How to create and use data configs |
| [Global Events](GlobalEvents-Readme) | How to create and use global events |
| [Code Generators](CodeGenerators) | Code Generators usage |
| [Pathfinding Package](https://github.com/chromealex/ecs-submodule/tree/master/ECSPathfinding) | Here is Pathfinding Package readme |
| [Serializer Package](https://github.com/chromealex/ecs-submodule/tree/master/ECSSerializer) | Here is Serializer Package readme |

## Contact Me
Telegram: https://t.me/chromealex</br>
E-Mail: chrome.alex@gmail.com</br>
Facebook: https://www.facebook.com/chrome.alex</br>

## How It Works
![](https://github.com/chromealex/ecs/blob/master/Readme/HowItWorks.png?raw=true "How It Works")
## Update
![](https://github.com/chromealex/ecs/blob/master/Readme/UpdateTick.png?raw=true "Update Tick")
