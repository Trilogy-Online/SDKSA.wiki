# Creating a blip on the client

On this page you will find out how you can create a client-side blip. To do this, just look at the simple example below.

```cpp
#include <iostream>

import TrilogyOnline.SDK.Fundamental;
import TrilogyOnline.SDK.Game;
import TrilogyOnline.SDK.Version;
import TrilogyOnline.SDK.Blip;
import TrilogyOnline.SDK.Player;

using namespace TrilogyOnline;
using namespace TrilogyOnline::API;

class CBlipState : public CBlip::CState
{
public:
	void OnStreamIn(CBlip& blip, CPlayer& forPlayer) override
	{
		std::cout << "You see the blip!" << std::endl;
	}

	void OnStreamOut(CBlip& blip, CPlayer& forPlayer) override
	{
		std::cout << "You don't see the blip anymore..." << std::endl;
	}

	void OnSyncingUserDataUpdated(CBlip& blip, const UInt64 oldValue, const UInt64 newValue) override
	{

	}
};

CBlipState BlipState;

CBlip* Blip = nullptr;

void Startup(CGame& game)
{
	Blip = game.CreateBlip({ 0.f, 0.f, 0.f }, CBlip::ESprite::PropertyGreen, CBlip::EColor::White, 2, true);

	Blip->SetState(&BlipState);
}

void Shutdown(CGame& game)
{
	delete Blip;
}

UInt32 GetSDKVersion()
{
	return Version;
}
```
