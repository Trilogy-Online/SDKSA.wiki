### CPlayer

The interface of the player.

### Constants

| Name    | Description                            |
|---------|----------------------------------------|
| Maximum | The maximum amount that can be created |

### Nested classes

| Name        | Description                                        |
|-------------|----------------------------------------------------|
| EFacing     | Enum of the facing for the methods of attachment.  |
| EWeapon     | Enum of the weapons.                               |
| EWeaponSlot | Enum of the weapon slots.                          |
| EFightStyle | Enum of the fight styles.                          |
| ESeat       | Enum of the seats.                                 |
| EPlacement  | Enum of the placements.                            |
| EHand       | Enum of the hands.                                 |
| CState      | Class of the state.                                |

### Methods

| Name                      | Description                                                                               | Available on the client | Available on the server |
|---------------------------|-------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| GetWeaponSlotByWeapon     | Gets the weapon slot by the weapon.                                                        | Yes                     | Yes                     |
| SetState                  | Sets the state.                                                                           | Yes                     | Yes                     |
| GetState                  | Gets the state.                                                                           | Yes                     | Yes                     |
| AttachToVehicle           | Attaches to the vehicle.                                                                  | Yes                     | Yes                     |
| AttachToObject            | Attaches to the object.                                                                   | Yes                     | Yes                     |
| GiveWeapon                | Gives the weapon.                                                                         | Yes                     | Yes                     |
| RemoveWeapon              | Removes the weapon.                                                                       | Yes                     | Yes                     |
| RemoveAllWeapons          | Removes all the weapons.                                                                  | Yes                     | Yes                     |
| SetActiveWeaponSlot       | Sets the active weapon slot.                                                              | Yes                     | Yes                     |
| GetActiveWeaponSlot       | Gets the active weapon slot.                                                              | Yes                     | Yes                     |
| SetAmmo                   | Sets the ammo.                                                                            | Yes                     | Yes                     |
| GetAmmo                   | Gets the ammo.                                                                            | Yes                     | Yes                     |
| FireGun                   | To fire a gun.                                                                            | Yes                     | Yes                     |
| SetMaxHealth              | Sets the max health.                                                                      | Yes                     | Yes                     |
| GetMaxHealth              | Gets the max health.                                                                      | Yes                     | Yes                     |
| SetHealth                 | Sets the health.                                                                          | Yes                     | Yes                     |
| GetHealth                 | Gets the health.                                                                          | Yes                     | Yes                     |
| SetArmor                  | Sets the armor.                                                                           | Yes                     | Yes                     |
| GetArmor                  | Gets the armor.                                                                           | Yes                     | Yes                     |
| SetFightStyle             | Sets the fight style.                                                                     | Yes                     | Yes                     |
| GetFightStyle             | Gets the fight style.                                                                     | Yes                     | Yes                     |
| SetModelId                | Sets the model ID.                                                                        | Yes                     | Yes                     |
| GetModelId                | Gets the model ID.                                                                        | Yes                     | Yes                     |
| ToggleDucking             | Toggles ducking.                                                                          | Yes                     | Yes                     |
| IsDucking                 | Checks the player is ducking.                                                             | Yes                     | Yes                     |
| EnterVehicleAsDriver      | Forces the player to start entering the vehicle as driver.                                | Yes                     | Yes                     |
| EnterVehicleAsPassenger   | Forces the player to start entering the vehicle as passenger.                             | Yes                     | Yes                     |
| LeaveVehicle              | Forces the player to start leaving the vehicle.                                           | Yes                     | Yes                     |
| PutIntoVehicleAsDriver    | Puts into the vehicle as a driver.                                                        | Yes                     | Yes                     |
| PutIntoVehicleAsPassenger | Puts into the vhicle as a passenger.                                                      | Yes                     | Yes                     |
| RemoveFromVehicleAndPutAt | Removes from the vehicle and puts at position.                                            | Yes                     | Yes                     |
| GetVehicle                | Gets the vehicle.                                                                         | Yes                     | Yes                     |
| GetSeat                   | Gets the seat in the vehicle.                                                             | Yes                     | Yes                     |
| GetPlacement              | Gets the placement.                                                                       | Yes                     | Yes                     |
| Spawn                     | Spawns the player with the specified properties.                                          | Yes                     | Yes                     |
| SendUnreliableMessage     | Sends an unreliable message to the client. There is a chance that it won't get delivered. | No                      | Yes                     |
| SendReliableMessage       | Sends a reliable message to the client. The message will be delivered in any case.        | No                      | Yes                     |