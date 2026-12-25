# Google Play Games Services

> --------------------- ------------------------------------------------------------------------------------------
> __Type__              [Library][api.type.Library]
> __Revision__          [REVISION_LABEL](REVISION_URL)
> __Keywords__          google, google play games services, achievements, leaderboards
> __Platforms__         Android
> __Sample__            [GitHub](https://github.com/solar2d/com.solar2d-plugin.gpgs.v3/tree/master/src/Corona)
> --------------------- ------------------------------------------------------------------------------------------


## Overview

This plugin enables access to Google Play Games Services API, such as achievements, leaderboards and snapshots(Saved Games).

Make sure you check out [Google's Setup Guide](https://developers.google.com/games/services/console/enabling) to get before getting started with the plugin.

<div class="docs-tip-outer docs-tip-color-alert">
<div class="docs-tip-inner-left">
<div class="fa fa-exclamation-circle" style="font-size: 35px;"></div>
</div>
<div class="docs-tip-inner-right">


If you encounter <nobr>Google Play Games Services</nobr> login issues/errors after implementing this plugin, ensure that you have enabled <nobr>__Google Play Developer API__</nobr> within the [Google Play Developer Console](https://console.developers.google.com/).


To use [snapshots][plugin.gpgs3.snapshots], turn on __Saved&nbsp;Games__ for your game in the [Google Play Console](https://play.google.com/console/) under Play Games Services configuration.

This plugin requires Android 7.0 (API level 24) or higher. If your `build.settings` sets a lower `minSdkVersion`, it is raised to 24 when the app is built.

</div>
</div>

<div class="guide-notebox-imp">
<div class="notebox-title-imp">Important</div>

If you deploy the application locally using `Copy to device`, <nobr>Google Play Games Services</nobr> will not work. You must use Google Play's testing tracks(internal, closed or open testing) to deploy your application.

</div>


## Changes from GPGS V2 to V3


### Changed Apis

#### [gpgs.init()][plugin.gpgs3.init]
Initialize is now required and will attempt to sign in the player automatically

#### [gpgs.isConnected(listener)][plugin.gpgs3.isConnected]
isConnected is now async and has a callback. use isConnected to check if a player is automatically connected via [init][plugin.gpgs3.init] or manually [login][plugin.gpgs3.login] functions

#### [gpgs.isAuthenticated()][plugin.gpgs3.isAuthenticated]
Returns the result of the last sign-in check, whether the player was signed in automatically by [gpgs.init()][plugin.gpgs3.init] or by [gpgs.login()][plugin.gpgs3.login].

#### [gpgs.login()][plugin.gpgs3.login]
Signs in through Google Play Games Services v2. The old Google Sign-In API is no longer used. The `useDrive` param is ignored, because [Snapshots][plugin.gpgs3.snapshots] no longer need a separate Drive login.

#### [gpgs.logout()][plugin.gpgs3.logout]
Google Play Games Services v2 has no sign-out. Logging out only applies to your app, until the next user initiated login or app restart.

#### [gpgs.getServerAuthCode()][plugin.gpgs3.getServerAuthCode]
The code no longer includes access to the player's email address or Google Drive.

### No longer supported functions

#### gpgs.setPopupPosition()

#### gpgs.showSettings()

#### gpgs.loadGame()

#### gpgs.clearNotifications()

#### gpgs.videos.*

### Revert back to [gpgs.v2][plugin.gpgs2] to use these functions



## Syntax

	local gpgs= require( "plugin.gpgs.v3" )

## Project Settings

To use this plugin, add an entry into the `plugins` table of `build.settings`. When added, the build server will integrate the plugin during the build phase.
``````{ brush="lua" gutter="false" first-line="1" highlight="[5,6,7,8]" }
settings = {

	plugins =
	{
		["plugin.gpgs.v3"] =
		{
			publisherId = "com.solar2d",
		},
	},
}
``````
Additionally, you must specify the <nobr>Google Play Games App ID</nobr> in the `android` table of `build.settings` as the `googlePlayGamesAppId` key:

``````{ brush="lua" gutter="false" first-line="1" highlight="[5,6]" }
settings = {

	android =
	{
		googlePlayGamesAppId = "YOUR_APPLICATION_ID",
		minSdkVersion = "24",
	},
}
``````
## Nodes

The plugin is divided into API nodes for better organization.

#### [gpgs.achievements][plugin.gpgs3.achievements]

#### [gpgs.leaderboards][plugin.gpgs3.leaderboards]

#### [gpgs.players][plugin.gpgs3.players]

#### [gpgs.events][plugin.gpgs3.events]

#### [gpgs.snapshots][plugin.gpgs3.snapshots]



## gpgs.*

## Overview

This is the base API node for the plugin. It manages connection to the Google's servers, authentication and general SDK tasks.

## Functions

#### [gpgs.init()][plugin.gpgs3.init]

#### [gpgs.enableDebug()][plugin.gpgs3.enableDebug]

#### [gpgs.isConnected(listener)][plugin.gpgs3.isConnected]

#### [gpgs.isAuthenticated()][plugin.gpgs3.isAuthenticated]

#### [gpgs.login(params)][plugin.gpgs3.login]

#### [gpgs.logout()][plugin.gpgs3.logout]

#### [gpgs.getAccountName(listener)][plugin.gpgs3.getAccountName]

#### [gpgs.getServerAuthCode(params)][plugin.gpgs3.getServerAuthCode]

#### [gpgs.loadImage(params)][plugin.gpgs3.loadImage]


## Events

#### [login][plugin.gpgs3.event.login]

#### [getAccountName][plugin.gpgs3.event.getAccountName]

#### [getServerAuthCode][plugin.gpgs3.event.getServerAuthCode]

#### [loadGame][plugin.gpgs3.event.loadGame]

#### [loadImage][plugin.gpgs3.event.loadImage]

## Types

#### [Game][plugin.gpgs3.type.Game]
