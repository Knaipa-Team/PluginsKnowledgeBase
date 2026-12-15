# Resto.Front.Api.ExternalCompanyInfoService

1. [Requirements](https://pyrus.com/t#kb/article/TZ2aHrX2Fy9?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/TZ2aHrX2Fy9?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapiexternalcompanyinfoservice-TZ2aHrX2Fy9?h=3-installation)
4. [Config setup](https://pyrus.com/t#kb/article/restofrontapiexternalcompanyinfoservice-TZ2aHrX2Fy9?h=4-config-setup)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapiexternalcompanyinfoservice-TZ2aHrX2Fy9?h=5-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapiexternalcompanyinfoservice-TZ2aHrX2Fy9?h=6-changelog)

### Requirements

To install the plugin, Syrve version 8.7 or higher are required.

### Description

Integration is used to create online lookup of the company by VAT ID to speed up issuing VAT Invoices

### Installation

Download [Resto.Front.Api.ExternalCompanyInfoService](https://downloads.syrve.online/plugins/Resto%20ExternalCompanyInfoService/) plugin.

Create a directory [Resto.Front.Api.ExternalCompanyInfoService](https://downloads.syrve.online/plugins/Resto%20ExternalCompanyInfoService/) in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

### Config setup

#### Italian version

To configure the plugin, open the Resto.Front.Api file. ExternalCompanyInfoService.dll.config. Edit the following settings in the middle block of the configuration file:

IsActive=true

Name=Tecnologica

IDPVCedente

PartitaIVACedente - your company TaxID(11 digits)

ForzaCertificazione

Country=IT

in the block above and below change only the field

"IsActive=false"

#### Poland version

To configure the plugin, open the Resto.Front.Api file. ExternalCompanyInfoService.dll.config. Edit the following settings in the lowest block of the configuration file:

IsActive=true

APIKey= GUS service API key

Name=GUS

Country=PL

in the all blocks above change only the field

"IsActive=false"

#### Bulgarian version

To configure the plugin, open the Resto.Front.Api file. ExternalCompanyInfoService.dll.config. Edit the following settings in the uppermost block in a configuration file:

IsActive=true

IsTest=true

ApiId=ViesaApi service API ID

ApiKey=ViesaApi service API key

Name=ViesaApi

Country=BG

in the all blocks below change only the field

"IsActive=false"

### Features of work

Main scenario

1. The cashier selects the function - Find an organization in an external system

2. Syrve POS displays the input form + prompts the user for the correct VAT format

3. The cashier enters the VAT (in the correct format) that was provided by the client.

4. Selects the Search function

5. Syrve POS sends a request to the transport, transport to the external system.

6. External system processes the request

7. The organization is found, the external system returns to transport, transport to the front

8. Syrve POS displays the details of the found organization in the "Organization details" window.

9. The cashier confirms that the data is correct. Selects the Save function

10. The front saves the new organization in the list of organizations

11.The organization and its details are selected as the invoice organization (in case the organization is

searched from the cash register window)

#### Italian version

Search for an organization by taxid

Search only by Country (IT)+ TaxID(11 digits) = 13 characters. (must be 2 letters = country code. Small letters are allowed. Under the hood it = IT and 11 digits

The external system searches only for Italian organizations.

The details of the organization that came from the service can be changed (for example, Recipient Code - comes empty, must be filled in manually)

2 windows in the Front UI where the cashier can search:

from the all organizations window (front main page, "List of organizations" button)

from the payment window, when selecting an invoice (order payment screen)

#### Poland version

Search only by VatID(10 digits).

The external system searches only for Poland organizations.

The details of the organization that came from the service can be changed manualy

2 windows in the Front UI where the cashier can search:

from the all organizations window (front main page, "List of organizations" button)

from the payment window, when selecting an invoice (order payment screen)

#### Bulgarian version

Search only by VatID.

The external system searches only for Bulgarian organizations.

The details of the organization that came from the service can be changed manualy

2 windows in the Front UI where the cashier can search:

from the all organizations window (front main page, "List of organizations" button)

from the payment window, when selecting an invoice (order payment screen)

### Changelog



