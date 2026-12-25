# gpgs.logout()

> --------------------- ------------------------------------------------------------------------------------------
> __Type__              [Function][api.type.Function]
> __Return value__      none
> __Revision__          [REVISION_LABEL](REVISION_URL)
> __Keywords__          Google Play Games Services, game network, gpgs
> __See also__          [gpgs.*][plugin.gpgs3]
> --------------------- ------------------------------------------------------------------------------------------

## Overview

Logs out the current player from your app.

Google Play Games Services v2 does not let games sign the player out of their Google Play Games account. After this call the plugin acts as logged out until [gpgs.login()][plugin.gpgs3.login] is called with `userInitiated = true` or the app is restarted. Players can manage automatic sign-in from the Google Play Games settings on their device.

## Syntax

	gpgs.logout()