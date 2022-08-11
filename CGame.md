### CGame

Interface of the game.

### Nested classes

| Name               | Descirption                                  |
|--------------------|----------------------------------------------|
| CState             | Class of the state.                          |

### Methods

| Method                               | Description                                                                                                                   | Available on the client | Available on the server |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| SetState                             | Sets the state.                                                                                                               | Yes                     | Yes                     |
| GetState                             | Gets the state.                                                                                                               | Yes                     | Yes                     |
| CreateBlip                           | Creates a blip.                                                                                                               | Yes                     | Yes                     |
| CreateCheckpoint                     | Creates a checkpoint.                                                                                                         | Yes                     | Yes                     |
| CreateObject                         | Creates an object.                                                                                                            | Yes                     | Yes                     |
| CreatePickup                         | Creates a pickup.                                                                                                             | Yes                     | Yes                     |
| CreateVehicle                        | Creates a vehicle.                                                                                                            | Yes                     | Yes                     |
| SendUnreliableMessage                | Sends an unreliable message to the server. There is a chance that it won't get delivered.                                     | Yes                     | No                      |
| SendReliableMessage                  | Sends a reliable message to the server. The message will be delivered in any case.                                            | Yes                     | No                      |
| CreateScreenBrowser                  | Creates a browser on the screen.                                                                                              | Yes                     | No                      |
| CreateBrowserBoolMultiArgument       | Creates a argument of type bool, which can be passed to an event in the browser.                                              | Yes                     | No                      |
| CreateBrowserInt8MultiArgument       | Creates a argument of type int8, which can be passed to an event in the browser.                                              | Yes                     | No                      |
| CreateBrowserUInt8MultiArgument      | Creates a argument of type uint8, which can be passed to an event in the browser.                                             | Yes                     | No                      |
| CreateBrowserInt16MultiArgument      | Creates a argument of type int16, which can be passed to an event in the browser.                                             | Yes                     | No                      |
| CreateBrowserUInt16MultiArgument     | Creates a argument of type uint16, which can be passed to an event in the browser.                                            | Yes                     | No                      |
| CreateBrowserInt32MultiArgument      | Creates a argument of type int32, which can be passed to an event in the browser.                                             | Yes                     | No                      |
| CreateBrowserUInt32MultiArgument     | Creates a argument of type uint32, which can be passed to an event in the browser.                                            | Yes                     | No                      |
| CreateBrowserInt64MultiArgument      | Creates a argument of type int64, which can be passed to an event in the browser.                                             | Yes                     | No                      |
| CreateBrowserUInt64MultiArgument     | Creates a argument of type uint64, which can be passed to an event in the browser.                                            | Yes                     | No                      |
| CreateBrowserFloatMultiArgument      | Creates a argument of type float, which can be passed to an event in the browser.                                             | Yes                     | No                      |
| CreateBrowserDoubleMultiArgument     | Creates a argument of type double, which can be passed to an event in the browser.                                            | Yes                     | No                      |
| CreateBrowserLongDoubleMultiArgument | Creates a argument of type long double, which can be passed to an event in the browser.                                       | Yes                     | No                      |
| CreateBrowserStringMultiArgument     | Creates a argument of type string, which can be passed to an event in the browser.                                            | Yes                     | No                      |
| CreateBrowserArrayViewMultiArgument  | Creates a argument of type array, which can be passed to an event in the browser. This object will not own nested arguments.  | Yes                     | No                      |
| CreateBrowserObjectViewMultiArgument | Creates a argument of type object, which can be passed to an event in the browser. This object will not own nested arguments. | Yes                     | No                      |
| CreateBrowserArrayMultiArgument      | Creates a argument of type array, which can be passed to an event in the browser. This object will own nested arguments.      | Yes                     | No                      |
| CreateBrowserObjectMultiArgument     | Creates a argument of type object, which can be passed to an event in the browser. This object will own nested arguments.     | Yes                     | No                      |
| ToggleArea69SAMSite                  | Toggles SAM on Area 69. Rockets will stop launching if you disable it.                                                        | Yes                     | No                      |
| IsArea69SAMSiteEnabled               | Checks the SAM on Area 69 is enabled.                                                                                         | Yes                     | No                      |
| ToggleAircraftCarrierSAMSite         | Toggles SAM on aircraft in SF. Rockets will stop launching if you disable it.                                                 | Yes                     | No                      |
| IsAircraftCarrierSAMSiteEnabled      | Checks the SAM on aircraft in SF is enabled.                                                                                  | Yes                     | No                      |
| SetControllablePlayerMoney           | Sets the amount of money to the player.                                                                                       | Yes                     | No                      |
| GetControllablePlayerMoney           | Gets the amount of money to the player.                                                                                       | Yes                     | No                      |
| ToggleCursor                         | Toggles the cursor.                                                                                                           | Yes                     | No                      |
| SetCamera                            | Sets the camera on the fixed position.                                                                                        | Yes                     | No                      |
| SetMovingCamera                      | Sets the moving camera.                                                                                                       | Yes                     | No                      |
| SetCameraBehindControllablePlayer    | Sets the camera behind the player.                                                                                            | Yes                     | No                      |
| SetWeather                           | Sets the weather.                                                                                                             | Yes                     | No                      |
| SetClock                             | Sets the time on the clock.                                                                                                   | Yes                     | No                      |
| ToggleHUDDisplay                     | Toggles the display of the HUD .                                                                                              | Yes                     | No                      |
| ToggleAreaNameDisplay                | Toggles the display of the area name.                                                                                         | Yes                     | No                      |
| ToggleVehicleNameDisplay             | Toggles the display of the vehicle name.                                                                                      | Yes                     | No                      |
| ToggleRadarDisplay                   | Toggles the display of the radar.                                                                                             | Yes                     | No                      |
| GetControllablePlayer                | Gets the pointer to the player.                                                                                                       | Yes                     | No                      |
| Quit                                 | Quits the game.                                                                                                               | Yes                     | No                      |
| GetMousePositionDelta                | Gets the delta of the mouse position per frame.                                                                               | Yes                     | No                      |
| GetWindowSize                        | Gets the size of the window of the game.                                                                                      | Yes                     | No                      |
| CalcScreenCoords                     | Calculates screen coords from world coords.                                                                                   | Yes                     | No                      |
| RequestModel                         | Requests that the model be loaded into memory.                                                                                | Yes                     | No                      |
| LoadAllRequestedModels               | Loads all requested models. The game can get freezing.                                                                        | Yes                     | No                      |
| ServerStartup                        | Starts the server.                                                                                                            | No                      | Yes                     |
| ServerShutdown                       | Stops the server.                                                                                                             | No                      | Yes                     |