# Resto.Front.Api.CashlogyPlugin

1. [Requirements](#requirements)
2. [Description](#description)
3. [Installation](#installation)
4. [Changelog](#changelog)

### Requirements

To use the integration you must be at 8.7 Syrve version or higher.

### Description

Plugin is used to configure the integration of Cashlogy cash mashine with the Syrve POS system and cash register.

### Installation

Download [Resto.Front.Api.CashlogyPlugin](https://downloads.syrve.online/plugins/Resto%20Cashlogy/) plugin.

Create a directory Resto.Front.Api.CashlogyPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

In the configuration file "Resto.Front.Api.CashlogyPlugin.dll" you must enter the following information in the appropriate fields:



- IP adress of the Cashlogy machine
- Connection port number
- Leave "reconnect timeout" at 30 for the first launches. The item can be changed later if there are breaks in the connection
- If you are using Cashlogy machine - put "false" in the "UseSimulator" section

### Changelog



