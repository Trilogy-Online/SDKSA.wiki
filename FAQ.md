# FAQ

This page contains answers to questions you may have when using the SDK.

## Q: Where can I get the server files and the product key?
A: Server files and product key are only given to [Boosty](https://boosty.to/trilogy-online) or [Patreon](https://www.patreon.com/Trilogy_Online) subscribers upon request.

## Q: ABI?
A: The client and server are compiled by MSVC with C++ 20.

## Q: Creating entities via `CGame` returns a raw pointer. How do I release resources correctly?
A: All objects created with `CGame` have a virtual destructor, so you can delete any object with the `delete` operator. Note that when calling the `Shutdown` procedure, you must remove all entities that you have created. Otherwise it will cause a memory leak.

## Q: How can I kick a player on the server?
A: Just call the `delete` operator for it.

## Q: How does multiplayer download resources to the client?
A: The only thing that will download multiplayer is your gamemode DLL. It will be downloaded from the Trilogy Online servers. You will have to place it through your account on our website. All other resources you can download on your own after this DLL is started. You will need to write your own code to download the resources from your server. This solution will allow you to use your own resource protection algorithms, your own compression methods, etc.

## Q: Can I implement a voice chat?
A: You have all the CEF features for that.

## Q: How can I interface with the database?
A: You can use MySQL and MySQL Connector/C++ to do this. You can download MySQL Connector/C++ from the official [MySQL website](https://dev.mysql.com/downloads/connector/cpp/). More information can be found here [Connector/C++ 8.0 X DevAPI Reference](https://dev.mysql.com/doc/dev/connector-cpp/8.0/devapi_ref.html). Actually, you don't have to use MySQL. You can use whatever you prefer.