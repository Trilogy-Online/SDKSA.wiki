### CVehicle

The interface of the vehicle.

### Constants

| Name    | Description                            |
|---------|----------------------------------------|
| Maximum | The maximum amount that can be created |

### Nested classes

| Name               | Description                       |
|--------------------|-----------------------------------|
| ETire              | Enum of the tires.                |
| EDoor              | Enum of the doors.                |
| EDoorState         | Enum of the door states.          |
| EPanel             | Enum of the panels.               |
| EPanelState        | Enum of the panel states.         |
| ELightsState       | Enum of the lights states.        |
| CPainting          | Class of the painting.            |
| CHydraulicForces   | Class of the hydraulic forces.    |
| CLandingGearStatus | Class of the landing gear status. |
| CState             | Class of the state.               |

### Methods

| Name                      | Description                                                                      | Available on the client | Available on the server |
|---------------------------|----------------------------------------------------------------------------------|-------------------------|-------------------------|
| SetState                  | Sets the state.                                                                  | Yes                     | Yes                     |
| GetState                  | Gets the state.                                                                  | Yes                     | Yes                     |
| AddMod                    | Adds the modification (bumper, spoiler, etc.).                                   | Yes                     | Yes                     |
| RemoveMod                 | Removes the modification.                                                        | Yes                     | Yes                     |
| AttachToVehicle           | Attaches to the vehicle.                                                         | Yes                     | Yes                     |
| AttachToObject            | Attaches to the object.                                                          | Yes                     | Yes                     |
| SetPainting               | Sets the painting.                                                               | Yes                     | Yes                     |
| GetPainting               | Gets the painting.                                                               | Yes                     | Yes                     |
| SetPaintjob               | Sets the paintjob.                                                               | Yes                     | Yes                     |
| GetPaintjob               | Gets the paintjob.                                                               | Yes                     | Yes                     |
| SetHydraulicForces        | Sets the hydraulic forces.                                                       | Yes                     | Yes                     |
| GetHydraulicForces        | Gets the hydraulic forces.                                                       | Yes                     | Yes                     |
| ResetHydraulics           | Resets hydraulics.                                                               | Yes                     | Yes                     |
| SetMovablePartAngle       | Sets angle of the movable part (a bucket in a tractor, a body in a truck, etc.). | Yes                     | Yes                     |
| GetMovablePartAngle       | Gets angle of the movable part.                                                  | Yes                     | Yes                     |
| ToggleTireInvulnerability | Toggles the invulnerability of the tire.                                         | Yes                     | Yes                     |
| IsTireInvulnerable        | Checks the tire is invulnerable.                                                 | Yes                     | Yes                     |
| FixTire                   | Fixes the tire.                                                                  | Yes                     | Yes                     |
| DamageTire                | Damages the tire.                                                                | Yes                     | Yes                     |
| IsTireDamaged             | Checks the tire is damaged.                                                      | Yes                     | Yes                     |
| SetDoorOpenRatio          | Sets the open ratio of the door.                                                 | Yes                     | Yes                     |
| GetDoorOpenRatio          | Gets the open ratio of the door.                                                 | Yes                     | Yes                     |
| FixDoor                   | Fixes the door.                                                                  | Yes                     | Yes                     |
| DamageDoor                | Damages the door.                                                                | Yes                     | Yes                     |
| PopDoor                   | Pops the door.                                                                   | Yes                     | Yes                     |
| GetDoorState              | Gets the state of the door.                                                      | Yes                     | Yes                     |
| FixPanel                  | Fixes the panel.                                                                 | Yes                     | Yes                     |
| DamagePanel               | Dagames the panel.                                                               | Yes                     | Yes                     |
| PopPanel                  | Pops the panel.                                                                  | Yes                     | Yes                     |
| GetPanelState             | Gets the state of the panel.                                                     | Yes                     | Yes                     |
| SetLightsState            | Sets the state of the lights.                                                    | Yes                     | Yes                     |
| GetLightsState            | Gets the state of the lights.                                                    | Yes                     | Yes                     |
| ToggleTaxiLights          | Toggles the lights of the taxi.                                                  | Yes                     | Yes                     |
| IsTaxiLightsEnabled       | Checks the lights of the taxi is enabled.                                        | Yes                     | Yes                     |
| ToggleSiren               | Toggles the siren.                                                               | Yes                     | Yes                     |
| IsSirenEnabled            | Checks the siren is enabled.                                                     | Yes                     | Yes                     |
| ToggleEngineBroken        | Toggles the engine is broken.                                                    | Yes                     | Yes                     |
| IsEngineBroken            | Checks the engine is broken.                                                     | Yes                     | Yes                     |
| ToggleEngine              | Toggles the engine.                                                              | Yes                     | Yes                     |
| IsEngineRunning           | Checks the engine is running.                                                    | Yes                     | Yes                     |
| SetHealth                 | Sets the health.                                                                 | Yes                     | Yes                     |
| GetHealth                 | Gets the health.                                                                 | Yes                     | Yes                     |
| ToggleInvulnerability     | Toggles the invulnerability of the vehicle.                                      | Yes                     | Yes                     |
| IsInvulnerable            | Checks the vehicle is invulnerable.                                              | Yes                     | Yes                     |
| ToggleWatertight          | Toggles the watertight of the vehicle.                                           | Yes                     | Yes                     |
| IsWatertightEnabled       | Checks the watertight of the vehicle is enabled.                                 | Yes                     | Yes                     |
| SetDirtLevel              | Sets the level of the dirt.                                                      | Yes                     | Yes                     |
| GetDirtLevel              | Gets the level of the dirt.                                                      | Yes                     | Yes                     |
| Fix                       | Fixes all stuff of the vehicle.                                                  | Yes                     | Yes                     |
| Explode                   | Explodes the vehicle.                                                            | Yes                     | Yes                     |
| SetLandingGearStatus      | Sets the status of the landing gear.                                             | Yes                     | Yes                     |
| GetLandingGearStatus      | Gets the status of the landing gear.                                             | Yes                     | Yes                     |