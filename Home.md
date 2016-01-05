# Description

BlocksHub is a Logger & Block access API for world editing plugins. It provides a uniform way to access many block logger plugins and a simple way to check permissions to place a block.
Installation

To install the plugin simply follow those steps:

1. Download the plugin
1. Copy the jar file into the plugins folder
1. Restart the server 

# Download

Check [releases](https://github.com/SBPrime/BlocksHub/releases)

# Features:

* Provide uniform access to Block placing access plugins
* Provide uniform access to send blocks into Block logger plugins
* Provide uniform access to restore blocks using Block logger plugins 

## Supported block loggers:
* CoreProtect
* LogBlock
* Prism
* HawkEye
* LibelulaLogger (planed) 

## Supported block access plugins:
* WorldGuard
* Residence
* GriefPrevention
* Regios (planed)
* WatchBlock (planed) 

# Commands

All commands should by in this format: _/BlocksHub \<command\>_ or _/BH \<command\>_.

## Status

Display the plugin status

Permissions: BlocksHub.admin.state

## Reload

Reload blocks hub config

**Permissions:** BlocksHub.admin.reload

# Configuration

## **version** 

The configuration format version (do not change)


## **worlds** 

List of worlds that blocks hub works on (logging and access control). If you do not add your world here logging and access control will be disabled for it. Each entry is case insensitive. In each row you need to enter the full name of the world or use a regexp to define multiple worlds.

## Sample

    BlocksHub:
      version: 2
      worlds:
        - world
        - world_nether
        - world_the_end
        - world.*

# MCStats

This plugin uses MCStats to gather statistics. It gathers only the standard stats gathered for most of MCStat's enabled plugins (for example: OS, Java version, CPU, country, plugin and server version). For details what exactly is gathered click on the graph below. To disable the stats you need to disable stats gathering for MCStats (set opt-out to true in plugins/PluginMetrics/config.yml). This disables all the stats gathering for all plugins that use the default MCStats.

Thank you for using this plugin.

[![Thank you](http://api.mcstats.org/plugin-preview/BlocksHub.png)](http://mcstats.org/plugin/BlocksHub)

#Donate
**Programmer:** "an organism that turns caffeine and pizza into software". 

If you like you can buy me a pizza ;)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?business=SB_Prime%40poczta.onet.pl&cmd=_donations&lc=US&item_name=BlocksHub&bn=PP-DonationsBF%3Abtn_donateCC_LG.gif%3ANonHosted&rm=1&no_shipping=1&currency_code=USD)