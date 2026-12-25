# gpgs.isAuthenticated()

> --------------------- ------------------------------------------------------------------------------------------
> __Type__              [Function][api.type.Function]
> __Return value__      [Boolean][api.type.Boolean]
> __Revision__          [REVISION_LABEL](REVISION_URL)
> __Keywords__          Google Play Games Services, game network, gpgs
> __See also__          [gpgs..*][plugin.gpgs3]
> --------------------- ------------------------------------------------------------------------------------------

## Overview

Returns Boolean - `true` if the player was logged in at the last check. The check is made by [gpgs.init()][plugin.gpgs3.init], [gpgs.login()][plugin.gpgs3.login] and [gpgs.isConnected()][plugin.gpgs3.isConnected]. It finishes shortly after `gpgs.init()` returns, so use [gpgs.isConnected()][plugin.gpgs3.isConnected] with a listener to get an up to date result.

## Syntax

	gpgs.isAuthenticated()
