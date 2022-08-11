### CPhysical

The interface of the physical. Is the base class for `CObject`, `CPlayer`, `CVehicle`.

### Methods

| Name                  | Description                   | Available on the client | Available on the server |
|-----------------------|-------------------------------|:-----------------------:|-------------------------|
| SetVelocity           | Sets the velocity.            | Yes                     | Yes                     |
| GetVelocity           | Gets the velocity.            | Yes                     | Yes                     |
| SetRotationalVelocity | Sets the rotational velocity. | Yes                     | Yes                     |
| GetRotationalVelocity | Gets the rotational velocity. | Yes                     | Yes                     |
| SetMass               | Sets the mass.                | Yes                     | Yes                     |
| GetMass               | Gets the mass.                | Yes                     | Yes                     |
| SetRotationalMass     | Sets the rotatinal mass.      | Yes                     | Yes                     |
| GetRotationalMass     | Gets the rotational mass.     | Yes                     | Yes                     |
| ToggleControllability | Toggles the controllability.  | Yes                     | Yes                     |
| IsControllable        | Checks the controllability.   | Yes                     | Yes                     |