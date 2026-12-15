# Resto.Front.Api.SMGIntegrationPlugin

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=4-installation)
5. [Config setup](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=5-config-setup)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=5-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapismgintegrationplugin-KGLndbjeYiQ?h=6-changelog)

### Requirements

To install the plugin, Syrve version 8.0 and API version v7 are required.

### Description

Integration is used to configure the integration of SMG SMS Service with the Syrve POS system.

The plugin adds the ability to send SMS to the client about the readiness of the order, as well as adjustable SMS with freely selectable text.

### Technical documentation

Papa Johns Int'l Transaction API Documentation.pdf

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=f37110a3-ec06-457e-b3c2-16f27eb85abd">Papa Johns Int&#39;l Transaction API Documentation.pdf</a>
</div>

### Installation

Download [Resto.Front.Api.SMGIntegrationPlugin](https://downloads.syrve.online/plugins/Resto%20SMGIntegrationPlugin/) plugin.

Create a directory Resto.Front.Api.SMGIntegrationPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

### Config setup

To configure the plugin, open the Resto.Front.Api file. Resto.Front.Api.SMGIntegrationPlugin.dll.config Edit the following settings:

| Setting | Description |
| --- | --- |
| PhoneFrom | Phone from which the SMS will outcome |
| SMGConsumerIdentifire | Consumer Identifire from SMG service |
| SMGConsumerSecretKey | Consumer API Secret Key from SMG service |
| CreatedBy | Unique value for the location of the place where the Survey Taker had their experience. It needs to match exactly with the 6-digit StoreID in the hierarchy file(will be padded with 0s to 6 digits). |
| ProjectIdentifier | This will always use the same value each time you call the API |
| CountryCode | Value, that aligns with the CountryCode in the hierarchy file, as associated with the StoreID. Must contain the ISO Alpha-3 Country Codes –no other values are accepted. |
| OrderLanguage | Language of Syrve POS in which the plugin is installed |
| SMGServiceUrl | Link to the SMG service circuit for sending the second SMS |
| InvitationUrl | Link to the survey system, which is used to generate individual questionnaires from the second SMS |
| ExclusionDelayTime1 | The length of time that will pass before an SMS is sent about the readiness of the order, if the order was placed in a time period not included in Standard time |
| ExclusionDelayTime2 | The length of time that will pass before the second SMS is sent if the order was made in a time period not included in Standard time |
| StoreID | Syrve outlet ID |
| StandardDelayTime2 | The length of time that will pass before the second SMS is sent, if the order was made during the time period included in Standard time |
| StandardStartHour | Start time of the interval Standard time |
| StandardEndHour | End time of the interval Standard time |
| TwillioAccountSid | Account ID in the Twillio system |
| TwillioAuthToken | API token linked to an account in the Twillio system |
| SendOrderReadySMS | Is it necessary to send SMS about the readiness of the order "true/false" |
| SendSecondSMS | Is it necessary to send a second SMS "true/false" |

### Features of work

When setting up, it is necessary to take into account that any period of time that is outside of that specified in StandardStartHour and StandardEndHour will refer to Exclusion time, and the rules for sending SMS Exclusion time will apply for it

With the latest updates, the plugin has added the ability to interact with SMS providers like Infobip and Etisalat. Changes have been added to the configuration file:

Setting: SMSProvider

SmsProvider can take one of the following values:

EngageX

Twillio

Infobip

To connect to the infobip provider, you must enter the correct data in the fields indicated below; for other providers, leave the infobip fields unchanged. This information needs to be clarified with your SMS provider.

InfobipLogin

InfobipPassword

InfobipSenderAddr

InfobipServiceUrl

To connect to the Etisalat provider, you must enter the correct data in the fields indicated below; for other providers, leave the Etisalat fields unchanged. This information needs to be clarified with your SMS provider.

EngageXServiceUrl

EngageXLogin

EngageXPassword

EngageXSenderAddr

### Changelog

<div data-node="hintBlock" data-color="gray">

build 3.0.26 **[29 Sep 2026]**

</div>

- **[New feature  SOP-1229]** Plugins: Clean up plugin configurations;

