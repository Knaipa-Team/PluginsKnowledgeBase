# Resto.Front.Api.CASScalePlugin

1. [Requirements](https://pyrus.com/t#kb/article/JAOqhZAqK3a?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/JAOqhZAqK3a?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/documentation-template-JAOqhZAqK3a?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/JAOqhZAqK3a?h=4-installation)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapicasscaleplugin-JAOqhZAqK3a?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapicasscaleplugin-JAOqhZAqK3a?h=6-features-of-work)

### Requirements

To install the plugin, Syrve version 7.9 or higher are required.

### Description

Integration is used to configure the integration of CASPDS15/NT-200 scales with the Syrve POS system.

The plugin adds the ability to add scales as equipment to Syrve Office, connect it with Syrve POS system and use scales.

### Technical documentation

Preparing for work Read the document and make settings according to the information in it.

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=9dcc854f-445b-4f00-b1d5-72260f9393d1">inst PDS NT200.pdf</a>
</div>

### Installation

- Download [Resto.Front.Api.CASScalePlugin](https://downloads.syrve.online/plugins/Resto%20CASScale/) plugin.
- Create a directory Resto.Front.Api.CASScalePlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.
- Connect the scales to the computer, and also turn on the power for the sensor and display of the scales.
- Scales require separate programming using the scale display. To switch to the programming mode of the scales, press and hold the “Enter”(\*) button on the display, which is the second from the right, for 3 seconds, then press the “Zero” button, which is the farthest from the left, in order to switch to the programming mode data exchange.
- The combination “d01-0” should appear on the display of the scale - this is the identifier of the individual number of the scale. Using the arrow keys, you need to set any identifier between 1 and 99.
- After programming, you need to press the "Enter"(\*) key. This ID will be required when setting up integration with Syrve Office
- The combination “d02-0” should appear on the scale display - this is the ID of the COM(RS232) exchange setting. Use the arrow keys to set ID 1.
- After completing the programming of the scales, you must press the shutdown button to exit the programming mode.

### Setting up Syrve Office equipment

In Syrve Office (Administration - Equipment Setup) add scales (the scales installation option will appear only after the plugin is installed): CAS PDS 15/NT-200

During setup in Syrve Office, only the name of the equipment, the COM port number, as well as the scale number, which was specified during setup in point 5 of the instructions, can be changed. No other parameters need to be changed.

### Features of work

Scale programming is described in detail in paragraphs 8 and 10 of the instructions for using the scales, which is attached to the article.



