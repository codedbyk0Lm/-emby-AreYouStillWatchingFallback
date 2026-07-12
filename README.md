# EmbyPlugin.AreYouStillWatching-Fallback


## Introduction

This lightweight Emby Server plugin automatically stops playback of all (or selected) users at a time you choose, each day. It's a simple and reliable way to make sure streams end when they should, like after bedtime, without relying on individual "Are You Still Watching?" settings within the Emby App themselves. The reason why i created this plugin is because i experience issues with the "Are You Still Watching?" function not stopping playbacks for the users and causing ghost-streams. I am using this plugin myself aswell and experience no issues. The plugin is lightweight, so it runs well even on lower-end hardware. It will always be free to use. 


## Features

- Toggle server time within the plugin.
- Enable or disable the main stop function.
- Enable or disable a on-screen popup when it is forced to stop, with custom title and description text.
- Exclude users who are exempt from stopping their playback.


## New Features in v1.0.0.2

- Pause Timeout function.


## Installation

Installing plugins is very user friendly and does not require any experience to execute.
If you are unfamiliar with Github, you can download the plugin by clicking on "Releases" on the right, and then clicking on the DLL file under Assets of the version with the highest number.

Then, for example, if the Emby Server was installed on a Linux-based machine, simply upload the DLL into /var/lib/emby/plugins/ and restart the server.
If you do not have any rights to upload in this folder, you can temporarily change ownership to yourself and back to Emby using the chown command.
After this, you can find the plugin listed on the plugins tab in your Emby Server panel, under Advanced.

For instructions please visit the official documentation: https://emby.media/support/articles/Plugins.html#installing-plugins


*This plugin is independent and is not affiliated with Emby.
