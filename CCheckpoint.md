### CCheckpoint

The interface of the checkpoint.

### Constants

| Name    | Description                            |
|---------|----------------------------------------|
| Maximum | The maximum amount that can be created |

### Nested classes

| Name   | Description         |
|--------|---------------------|
| EType  | Enum of types.      |
| CState | Class of the state. |

### Methods

| Name             | Description                                                                               | Available on the client | Available on the server |
|------------------|-------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| SetState         | Sets the state.                                                                           | Yes                     | Yes                     |
| GetState         | Gets the state.                                                                           | Yes                     | Yes                     |
| SetType          | Sets the type.                                                                            | Yes                     | Yes                     |
| GetType          | Gets the type.                                                                            | Yes                     | Yes                     |
| SetNextPosition  | Sets the next position. It is the position the arrow inside the checkpoint is looking at. | Yes                     | Yes                     |
| GetNextPosition  | Gets the next position.                                                                   | Yes                     | Yes                     |
| SetRadius        | Sets the radius.                                                                          | Yes                     | Yes                     |
| GetRadius        | Gets the radius.                                                                          | Yes                     | Yes                     |
| SetColor         | Sets the color.                                                                           | Yes                     | Yes                     |
| GetColor         | Gets the color.                                                                           | Yes                     | Yes                     |
| SetPulsePeriod   | Sets the pulse period.                                                                    | Yes                     | Yes                     |
| GetPulsePeriod   | Gets the pulse period.                                                                    | Yes                     | Yes                     |
| SetPulseFraction | Sets the pulse fraction.                                                                  | Yes                     | Yes                     |
| GetPulseFraction | Gets the pulse fraction.                                                                  | Yes                     | Yes                     |
| SetRotateRate    | Sets the rotate rate.                                                                         | Yes                     | Yes                     |
| GetRotateRate    | Gets the rotate rate.                                                                     | Yes                     | Yes                     |