A generic plugin that allows for easy creation of Holographic Scoreboards using the [HolographicDisplays] plugin.

[Wiki](https://github.com/rlf/Holographic-Scoreboard/wiki)

# Introduction
Ever really missed a huge billboard displaying your awesome rating in some weird discipline on your server?

Wait no more! HolographicScoreboard will enable you to project anything you can get from commands displayed in beautiful holograms, and updated at fixed intervals.

Want to show the richest players on your server?

```
/hgs create richies 10m console baltop
```

Will give you something like this:
![ExampleScreen]

Want to show the most awesome Unarmed in an mcMMO environment?

```
/hgs create unarmed 5m console mctop unarmed
```

If you want to cleanup all holograms:

```
/hgs cleanup
```

Refresh a specific scoreboard NOW:

```
/hgs refresh richies
```

# Installation
This plugin **requires** [HolographicDisplays] and [ProtocolLib].

**NOTE:** If you are upgrading to v1.3.4 (replacing an existing installation), make sure to remove the existing jar-file first - the jar-file has been renamed.

## Usage
![UsageScreen]

## Configuration
Simply use the command line:
```
/hgs create myscoreboard 10m console bt top pvp 1
```

## Permission 
* One to rule-em all: `holographicscoreboard.admin`

## Features, Tickets or Suggestions?
* Check out [Enhancements]
* or the [Bugs] on GitHub

## Contributing
* Check out the code, and contribute! [![GitHubLogo]][GitHub]
* or [Donate][PayPal] using [![PayPalLogo]][PayPal]

## Disclaimer
This plugin utilizes Hidendra's plugin metrics system, which means that the following information is collected and sent to mcstats.org:

* A unique identifier
* The server's version of Java
* Whether the server is in offline or online mode
* The plugin's version
* The server's version
* The OS version/name and architecture
* The core count for the CPU
* The number of players online
* The Metrics version

Opting out of this service can be done by editing plugins/Plugin Metrics/config.yml and changing opt-out to true.

## Beta Releases
These builds have not been approved by the BukkitDev staff.
Use them at your own risk.

If you need pre-releases before Bukkit has approved them, they are available here:
https://github.com/rlf/Holographic-Scoreboard/releases

Latest beta-release: [v1.3.4](https://github.com/rlf/Holographic-Scoreboard/releases/download/v1.3.4/HolographicScoreboard.jar)

[HolographicDisplays]: http://dev.bukkit.org/bukkit-plugins/holographic-displays/ "Holographic Displays"
[ProtocolLib]: http://dev.bukkit.org/bukkit-plugins/protocollib "ProtocolLib"
[Enhancements]: https://github.com/rlf/Holographic-Scoreboard/issues?labels=enhancement&page=1&state=open "Enhancements"
[Bugs]: https://github.com/rlf/Holographic-Scoreboard/issues?labels=bug&page=1&state=open "Bugs"

[GitHubLogo]: http://describeme.museumvictoria.com.au/assets/logo-github.png "GitHubLogo"
[GitHub]: https://github.com/rlf/Holographic-Scoreboard "GitHub"
[PayPal]: https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=KXXBFNC8X2KQN&lc=DK&item_number=bukkit%2dholographic%2dscoreboard&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted "Donate"
[PayPalLogo]: http://rhema.fm/wp-content/uploads/2013/10/paypal.png "PayPal Logo"

[UsageScreen]: http://dev.bukkit.org/media/images/74/865/usage.png "Usage ScreenShot"
[ExampleScreen]: http://dev.bukkit.org/media/images/75/432/baltop.png "Example Screenie"