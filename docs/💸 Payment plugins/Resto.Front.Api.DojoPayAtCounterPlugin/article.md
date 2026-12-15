# Resto.Front.Api.DojoPayAtCounterPlugin

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [Installation](#installation)
5. [Config setup](#config-setup)
6. [Syrve Office Configuration](#syrve-office-configuration)
7. [Features of work](#features-of-work)
8. [Changelog](#changelog)

### Requirements

To install the plugin, Syrve version 8.0 and API version v8p1 are required.

### Description

Integration is used to configure the connection of Dojo terminals with the Syrve POS system.

The plugin adds the ability to connect terminals with Syrve POS system and use them for payment.

### Technical documentation

Preparing for work Read the document and make settings according to the information in it

[Dojo api documentation](https://docs.dojo.tech/pac/api/#servers)

### Installation

Download [Resto.Front.Api.DojoPayAtCounterPlugin](https://downloads.syrve.online/plugins/Resto%20DojoPayAtCounter/) plugin.

Create a directory Resto.Front.Api.DojoPayAtCounterPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

### Config setup

To configure the plugin, open the Resto.Front.Api file. ArgenteaPaymentPlugin.dll.config Edit the following settings:

Currency - Currency identifier (Example: GBP - Greate Britain pound)

AccountName - dojo account name

Token - API token received from the Dojo system

AmountMultiplier - The value of a whole minute currency (Example: 1GBP = 100 penny)

Url - URL to the Dojo system web socket (This information must be verified with the vendor)

ReconnectTimeout - Timeout between losing connection to pinpad and reconnect start

ResellerId - dojo resellerid (This information must be verified with the vendor)

SoftwareHouseId - dojo SoftwareHouseId (This information must be verified with the vendor)

EposId - dojo EposId (This information must be verified with the vendor)

MaxTerminalAttempts - identifier that shows how many times will Syrve POS try to get information from dojo terminal

TerminalAttemptTimeout - Timeout between Syrve POS attempts to get information from dojo terminal

ApiNotificationsTimeout - Timeout between Syrve POS gets api notification from dojo system

CardHolderNotPresent - Availability of the card holder (true/false)

### Syrve Office Configuration

Launch Syrve POS. Launch Syrve Office

Setting up a payment system

After launch, the payment type “DojoPayAtCounter Payment” will be loaded

Syrve Office - Retail sales - Payment types - Add

Configure the payment type “DojoPayAtCounter Payment” as an external. The payment type must be fiscal.

### Features of work

If the connection between the pinpad and the front is broken when paying again, the plugin, based on the last state of the pinpad, will decide how to end the previous failure situation automatically.

### Changelog





