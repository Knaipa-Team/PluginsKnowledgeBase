# Resto.Front.Api.AcrelecConnectorPlugin

1. [Requirements](https://pyrus.com/t#kb/article/documentation-template-HSvMhrgxEdA?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiacrelecconnectorplugin-PEZ9IesUP8d?h=4-installation)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapiacrelecconnectorplugin-PEZ9IesUP8d?h=5-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapiacrelecconnectorplugin-PEZ9IesUP8d?h=6-changelog)

### Requirements

To install the plugin, Syrve version 8.0 and is required.

### Description

The plugin is designed to interact with Acrelec customer screen.

### Technical documentation

Preparing for work Read the document and make settings according to the information in it

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=8a7579b9-35e5-450a-b4fa-492bdd892b1f">Arise_Generic_Interface_Specs_210622.pdf</a>
</div>

### Installation

Download [Resto.Front.Api.AcrelecConnectorPlugin](https://downloads.syrve.online/plugins/Resto%20AcrelecConnector/) plugin.

Create a directory Resto.Front.Api.AcrelecConnectorPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

To configure the plugin, open the Resto.Front.Api file. AcrelecConnectorPlugin.dll.config Edit the following settings

- IncludeRestaurantSectionsList - The setting is responsible for SyrveOffice groups, which will be displayed on the screen.
- PODType - Production Order Device Type displays the used queue in the network. The following values are available for

PODType:

FC – front counter

DT – drive-thru

WT – walk-thru

KIOSK - kiosk

HOT – hand-held device



- WorstationID - Worstation identifier. Can be numbers 1,2,3, etc
- OriginatorWorkstationID 
- ServerURL - The address where you can access the Acrelec buyer screen. Configured and delivered by Acrelec specialists.

### Features of work

With the plugin all products added to Syrve POS will be displayed on the Acrelec buyer's screen along with the price of each individual product, as well asthe final order amount.

Also added modifiers as well as compound products will be displayed on the Acrelec buyer's screen



### Changelog





