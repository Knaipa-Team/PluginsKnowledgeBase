# Resto.Front.Api.ServiceTimeManagerPlugin

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiservicetimemanagerplugin-GdGR4O1s6pc?h=1-requirments)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiservicetimemanagerplugin-GdGR4O1s6pc?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapiservicetimemanagerplugin-GdGR4O1s6pc?h=3-installation)
4. [Features of work](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=6-features-of-work)
5. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiservicetimemanagerplugin-GdGR4O1s6pc?h=4-common-issues-and-troubleshooting)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=8-changelog) 

### Requirments

To use the plugin, you will need Syrve POS version 9.1 or higher.

### Description

The plugin is designed to manage and accurately calculate services, with clear display and calculation of duration. An example would be childcare services in a store's playroom or restaurant. The cost of the service will vary depending on the length of time the child stays in the playroom, i.e., the duration of the service provided, without a predetermined and recorded duration.

### Installation

Download [Resto ServiceTimeManagerPlugin](https://downloads.syrve.online/plugins/Resto%20ServiceTimeManagerPlugin/) plugin.

Create a directory Resto ServiceTimeManagerPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

 The plugin must be installed on the main terminal and on all subordinate terminals. The number of licenses must correspond to the number of Syrve POS terminals on which the plugin is installed.

You need to create a separate group in BackOffice and add the services that will be used when working with the plugin to it.

After installation, you need to fill in the configuration file:

- IsSandbox - This setting controls whether the plugin's test mode is enabled. It should be disabled in production mode.
- MaxPeriodsCount - The setting regulates the number of pauses that can be set during service processing. It works according to the formula: Number of pauses = setting value + 1
- ServiceGap - This setting controls the rounding of service duration. That is, how much additional time the plugin will count as a single service duration. Example: Service duration = 1 hour, value of this setting = 5 minutes. For a duration of 1 hour and 4 minutes, payment will be made for 1 hour; for a duration of 1 hour, 5 minutes, and 1 second, payment will be made for 2 hours.
- ServiceDuration - The setting controls the duration of the service.
- ServiceProductsGroup - Settings for BackOffice. In the list of services, you will need to create a group with a name identical to this setting. After that, add services by time only to this group.

Features of work

1. After installing the plugin, you will see the “Time services” button on the order processing screen.

<img src="https://files.pyrus.com/services/kb?Id=11028c4d-f295-444d-88a5-5110979955cd" alt="image.png" width="1907" height="1079">

2. After clicking on this button, you will see a window in which you first need to add a guest. When adding a guest, you will need to specify their name and additional information (in the example with a children's room, this would be their age). 

<img src="https://files.pyrus.com/services/kb?Id=5df8fbb1-ff0a-4a77-908a-1d8935d53750" alt="image.png" width="436" height="184">

<img src="https://files.pyrus.com/services/kb?Id=d2031cd3-b672-497e-8dfb-a938882062a8" alt="image.png" width="311" height="166">

3. After adding a guest, you can edit them, add a new guest, or add a temporary service.

<img src="https://files.pyrus.com/services/kb?Id=441a0fea-98b6-4806-a3e4-2f26698232e5" alt="image.png" width="570" height="194">

4. After adding a temporary service, you can pause or stop it.

### Common issues and troubleshooting

\
You cannot add relevant services manually, as this may cause a fatal POS crash. Add services only through the plugin interface, which is accessed by clicking the button in the lower left corner of the order screen. The service will be added to the order screen only after the “Stop” button for the service is pressed. Before this button is pressed, the service will not be displayed on the front end, only in the plugin interface.



