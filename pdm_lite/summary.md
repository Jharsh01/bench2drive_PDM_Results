# PDM-Lite on Bench2Drive

- routes with a result: 211 of 220 (Bench2Drive's numbers are over all 220); 9 run without one (listed at the end)
- **driving score 97.04**, **success rate 92.4 %** (Bench2Drive's merge_route_json.py)
- mean route completion 99.4 %, mean penalty 0.973
- simulated 99 min in 4.8 h of leaderboard time (server start-up not included)

## Each scenario type

| scenario | routes | driving score | success | completion |
|---|---:|---:|---:|---:|
| InterurbanActorFlow | 5 | 76.5 | 3/5 | 85 % |
| InvadingTurn | 4 | 77.5 | 3/4 | 88 % |
| VanillaSignalizedTurnEncounterRedLight | 5 | 82.0 | 2/5 | 100 % |
| VehicleOpensDoorTwoWays | 5 | 88.0 | 3/5 | 100 % |
| MergerIntoSlowTrafficV2 | 4 | 89.3 | 2/4 | 100 % |
| ParkedObstacle | 5 | 92.0 | 4/5 | 100 % |
| SignalizedJunctionRightTurn | 5 | 92.0 | 4/5 | 100 % |
| OppositeVehicleTakingPriority | 5 | 92.0 | 4/5 | 100 % |
| SignalizedJunctionLeftTurnEnterFlow | 5 | 92.0 | 4/5 | 100 % |
| ParkedObstacleTwoWays | 5 | 93.3 | 4/5 | 100 % |
| SignalizedJunctionLeftTurn | 5 | 94.0 | 4/5 | 100 % |
| ParkingCutIn | 5 | 100.0 | 5/5 | 100 % |
| HazardAtSideLane | 5 | 100.0 | 5/5 | 100 % |
| ConstructionObstacleTwoWays | 5 | 100.0 | 5/5 | 100 % |
| AccidentTwoWays | 5 | 100.0 | 5/5 | 100 % |
| ParkingExit | 5 | 100.0 | 5/5 | 100 % |
| OppositeVehicleRunningRedLight | 5 | 100.0 | 5/5 | 100 % |
| NonSignalizedJunctionLeftTurn | 5 | 100.0 | 5/5 | 100 % |
| NonSignalizedJunctionRightTurn | 5 | 100.0 | 5/5 | 100 % |
| VehicleTurningRoute | 5 | 100.0 | 5/5 | 100 % |
| VehicleTurningRoutePedestrian | 4 | 100.0 | 4/4 | 100 % |
| BlockedIntersection | 5 | 100.0 | 5/5 | 100 % |
| MergerIntoSlowTraffic | 4 | 100.0 | 4/4 | 100 % |
| HighwayCutIn | 4 | 100.0 | 4/4 | 100 % |
| VanillaNonSignalizedTurn | 5 | 100.0 | 5/5 | 100 % |
| VanillaNonSignalizedTurnEncounterStopsign | 5 | 100.0 | 5/5 | 100 % |
| ConstructionObstacle | 5 | 100.0 | 5/5 | 100 % |
| Accident | 4 | 100.0 | 4/4 | 100 % |
| StaticCutIn | 5 | 100.0 | 5/5 | 100 % |
| CrossingBicycleFlow | 5 | 100.0 | 5/5 | 100 % |
| ParkingCrossingPedestrian | 5 | 100.0 | 5/5 | 100 % |
| YieldToEmergencyVehicle | 5 | 100.0 | 5/5 | 100 % |
| HazardAtSideLaneTwoWays | 5 | 100.0 | 5/5 | 100 % |
| HardBreakRoute | 5 | 100.0 | 5/5 | 100 % |
| ControlLoss | 5 | 100.0 | 5/5 | 100 % |
| EnterActorFlow | 3 | 100.0 | 3/3 | 100 % |
| PedestrianCrossing | 5 | 100.0 | 5/5 | 100 % |
| VanillaSignalizedTurnEncounterGreenLight | 5 | 100.0 | 5/5 | 100 % |
| SequentialLaneChange | 5 | 100.0 | 5/5 | 100 % |
| DynamicObjectCrossing | 5 | 100.0 | 5/5 | 100 % |
| HighwayExit | 5 | 100.0 | 5/5 | 100 % |
| InterurbanAdvancedActorFlow | 5 | 100.0 | 5/5 | 100 % |
| T_Junction | 4 | 100.0 | 4/4 | 100 % |
| NonSignalizedJunctionLeftTurnEnterFlow | 5 | 100.0 | 5/5 | 100 % |

## Infractions (all routes)

- collisions_vehicle: 5
- scenario_timeouts: 5
- collisions_layout: 5
- red_light: 3
- outside_route_lanes: 2
- vehicle_blocked: 2

## Routes that were not a success (16)

| route | scenario | score | completion | status | infractions |
|---:|---|---:|---:|---|---|
| [81](81_InvadingTurn/summary.md) | InvadingTurn | 9.8 | 51 % | Failed - Agent got blocked | collisions_layout x3; scenario_timeouts; vehicle_blocked |
| [137](137_InterurbanActorFlow/summary.md) | InterurbanActorFlow | 17.7 | 27 % | Failed - Agent got blocked | collisions_layout; vehicle_blocked |
| [47](47_OppositeVehicleTakingPriority/summary.md) | OppositeVehicleTakingPriority | 60.0 | 100 % | Completed | collisions_vehicle |
| [143](143_MergerIntoSlowTrafficV2/summary.md) | MergerIntoSlowTrafficV2 | 60.0 | 100 % | Completed | collisions_vehicle |
| [156](156_ParkedObstacle/summary.md) | ParkedObstacle | 60.0 | 100 % | Completed | collisions_vehicle |
| [199](199_SignalizedJunctionRightTurn/summary.md) | SignalizedJunctionRightTurn | 60.0 | 100 % | Completed | collisions_vehicle |
| [210](210_SignalizedJunctionLeftTurnEnterFlow/summary.md) | SignalizedJunctionLeftTurnEnterFlow | 60.0 | 100 % | Completed | collisions_vehicle |
| [144](144_InterurbanActorFlow/summary.md) | InterurbanActorFlow | 65.0 | 100 % | Completed | collisions_layout |
| [72](72_ParkedObstacleTwoWays/summary.md) | ParkedObstacleTwoWays | 66.6 | 100 % | Completed | outside_route_lanes; scenario_timeouts |
| [59](59_VanillaSignalizedTurnEncounterRedLight/summary.md) | VanillaSignalizedTurnEncounterRedLight | 70.0 | 100 % | Completed | red_light |
| [75](75_VehicleOpensDoorTwoWays/summary.md) | VehicleOpensDoorTwoWays | 70.0 | 100 % | Completed | scenario_timeouts |
| [76](76_VehicleOpensDoorTwoWays/summary.md) | VehicleOpensDoorTwoWays | 70.0 | 100 % | Completed | scenario_timeouts |
| [97](97_VanillaSignalizedTurnEncounterRedLight/summary.md) | VanillaSignalizedTurnEncounterRedLight | 70.0 | 100 % | Completed | red_light |
| [98](98_VanillaSignalizedTurnEncounterRedLight/summary.md) | VanillaSignalizedTurnEncounterRedLight | 70.0 | 100 % | Completed | red_light |
| [103](103_SignalizedJunctionLeftTurn/summary.md) | SignalizedJunctionLeftTurn | 70.0 | 100 % | Completed | scenario_timeouts |
| [189](189_MergerIntoSlowTrafficV2/summary.md) | MergerIntoSlowTrafficV2 | 97.1 | 100 % | Completed | outside_route_lanes |

## Routes run without a result (9): not in the scores above

| route | scenario | why |
|---:|---|---|
| 19 | EnterActorFlow | no result |
| 23 | MergerIntoSlowTraffic | no result |
| 32 | Accident | no result |
| 41 | InvadingTurn | no result |
| 52 | HighwayCutIn | no result |
| 91 | VehicleTurningRoutePedestrian | no result |
| 112 | EnterActorFlow | no result |
| 184 | MergerIntoSlowTrafficV2 | no result |
| 193 | T_Junction | no result |

Each route's folder has its summary.md, map.png and video.mp4; routes.csv has a row per route.
