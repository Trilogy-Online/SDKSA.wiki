You can create a browser inside the game to display your GUI. Trilogy Online uses CEF to implement an in-game browser. This page will give you information on how you can create a browser. Before reading this page, we recommend that you read the [quckstart](https://github.com/Trilogy-Online/SDKSA/wiki/Quickstart).

There are two types of browser you can use. These are a browser on the screen and a browser on an in-game object (there are temporarily no methods for creating a browser on an in-game object). You must use the [CGame](https://github.com/Trilogy-Online/SDKSA/wiki/CGame) interface, a pointer to which you got in the `Startup` procedure, to create the browser. There are several methods:

```cpp
[[nodiscard]]
virtual CScreenBrowser* CreateScreenBrowser(const std::u16string_view url) = 0;

[[nodiscard]]
virtual CScreenBrowser* CreateScreenBrowser(const CVector2DInt32& position, const CVector2DUInt32& size, const std::u16string_view url) = 0;
```

The difference is that a browser to which you have not specified a size will automatically expand to the entire viewport. Ideally, you should create only one browser and use the [SPA architecture](https://en.wikipedia.org/wiki/Single-page_application). This optimizes browser rendering and saves RAM.

Example of creating a browser, immediately after loading the game in full screen:

```cpp
import TrilogyOnline.SDK.Fundamental;
import TrilogyOnline.SDK.Game;
import TrilogyOnline.SDK.Version;
import TrilogyOnline.SDK.ScreenBrowser;

using namespace TrilogyOnline;
using namespace TrilogyOnline::API;

CScreenBrowser* ScreenBrowser = nullptr;

void Startup(CGame& game)
{
	ScreenBrowser = game.CreateScreenBrowser(u"https://google.com/");
}

void Shutdown(CGame& game)
{
	delete ScreenBrowser;
}

UInt32 GetSDKVersion()
{
	return Version;
}
```