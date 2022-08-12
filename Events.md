Once you've created a browser, you probably want to know how you can make the browser communicate with the game and vice versa. Below is a simple example of how this can be implemented.

```cpp
#include <vector>
#include <memory>
#include <iostream>

import TrilogyOnline.SDK.Fundamental;
import TrilogyOnline.SDK.Game;
import TrilogyOnline.SDK.Version;
import TrilogyOnline.SDK.ScreenBrowser;

using namespace TrilogyOnline;
using namespace TrilogyOnline::API;

CGame* Game = nullptr;

class CScreenBrowserState : public CScreenBrowser::CState
{
public:
	void OnEvent(CScreenBrowser& screenBrowser, const std::u16string_view eventName, const std::vector<std::unique_ptr<CScreenBrowser::CMultiArgument>>& multiArguments) override
	{
		std::cout << "OnEvent: " << multiArguments[0]->AsInt32() << std::endl;
	}

	void OnLoadStart(CScreenBrowser& screenBrowser) override
	{
		std::vector<std::unique_ptr<CScreenBrowser::CMultiArgument>> multiArguments;

		multiArguments.emplace_back(Game->CreateBrowserInt32MultiArgument(1337));

		screenBrowser.Emit(u"MyEventInJS", multiArguments);
	}

	void OnLoadEnd(CScreenBrowser& screenBrowser, const Int32 httpStatusCode) override
	{

	}

	void OnLoadError(CScreenBrowser& screenBrowser, const std::u16string_view errorText, const std::u16string_view failedUrl) override
	{

	}
};

CScreenBrowserState ScreenBrowserState;

CScreenBrowser* ScreenBrowser = nullptr;

void Startup(CGame& game)
{
	Game = &game;

	ScreenBrowser = game.CreateScreenBrowser(u"page.html");

	ScreenBrowser->SetState(&ScreenBrowserState);

	ScreenBrowser->ToggleFocus(true);
	ScreenBrowser->ToggleInput(true);

	game.ToggleCursor(true);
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

```js
TrilogyOnline.Events.MyEventInJS = (value) =>
{
	console.log(`My value: ${ value }.`);

	TrilogyOnline.Emit("MyEventInCPP", value);
};
```