# gpgs.getServerAuthCode()

> --------------------- ------------------------------------------------------------------------------------------
> __Type__              [String][api.type.String]
> __Return value__      none
> __Revision__          [REVISION_LABEL](REVISION_URL)
> __Keywords__          Google Play Games Services, game network, gpgs
> __See also__          [gpgs.*][plugin.gpgs3]
> --------------------- ------------------------------------------------------------------------------------------

## Overview

Requests a special authentication code for a custom server that uses Google's OAuth Client api. The player must be logged in.

The code gives your server access to Google Play Games Services only. It does not include the player's email address or Google Drive.

## Syntax

	gpgs.getServerAuthCode(params)

##### params ~^(required)^~
_[Table][api.type.Table]._ Contains parameters — see the next section for details.

## Parameter Reference

##### serverId ~^(required)^~
_[String][api.type.String]._ Custom server's OAuth client id.

##### forceRefreshToken ~^(optional)^~
_[Boolean][api.type.Boolean]._ If `true`, your server receives a refresh token when it exchanges the code. Default is `false`.

##### listener ~^(optional)^~
_[Listener][api.type.Listener]._ Receives [getServerAuthCode][plugin.gpgs3.event.getServerAuthCode] event.
