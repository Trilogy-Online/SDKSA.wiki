# Quickstart

This page shows how to use this SDK to create server and client plugins.

![quickstart preview](https://user-images.githubusercontent.com/103882248/184287549-2f37ad05-0fe5-4400-a0c9-95d51f00bcbd.jpg)

## Server

The server is only available to [Boosty](https://boosty.to/trilogy-online) or [Patreon](https://www.patreon.com/Trilogy_Online) subscribers. After paying your subscription, you can get the server files and the product key.

## Visual Studio Solution Setup

This SDK takes advantage of C++ 20 features, including modules. Therefore, you will need the latest version of Visual Studio today. You can download the community version from the [Microsoft website](https://visualstudio.microsoft.com/ru/downloads/). After you install the latest version of Visual Studio, **you can watch [this video](https://youtu.be/j_dSj17Z-fI)** to understand how to configure the solution.

After you have compiled the gamemode DLL files for the client and server, you must move them to the desired location.

For the client:
```
%client path%/Dev/GameMode.dll
```
For the server:
```
%server path%/GameMode.dll
```

You don't have to do it manually, just set the path in the `Output Directory` in Visual Studio.

If you are successful, you can go to the guide you need.

## Guides

### Client

#### Entities

* [Creating a blip on the client](https://github.com/Trilogy-Online/SDKSA/wiki/Creating-a-blip-on-the-client)

#### CEF

* [Creating a browser](https://github.com/Trilogy-Online/SDKSA/wiki/Creating-a-browser)
* [The events of the browser](https://github.com/Trilogy-Online/SDKSA/wiki/The-events-of-the-browser)

### Server

#### Entities

* [Output a notification to the console when a player is connected and disconnected](https://github.com/Trilogy-Online/SDKSA/wiki/Output-a-notification-to-the-console-when-a-player-is-connected-and-disconnected)

## FAQ

If you have any questions, we recommend that you take a look at the [FAQ](https://github.com/Trilogy-Online/SDKSA/wiki/FAQ).

## Additional help

You can get more help from the community or from developers on our [Discrod server](https://discord.com/invite/cJNEbnCfgk). Join in!