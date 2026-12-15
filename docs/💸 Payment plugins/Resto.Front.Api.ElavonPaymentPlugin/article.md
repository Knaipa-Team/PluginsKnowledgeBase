# Resto.Front.Api.ElavonPaymentPlugin

1. [Requirements](#requirements)
2. [Description](#description)
3. [Installation](../../%F0%9F%93%A0%20Fiscal%20plugins/Resto.Front.Api.DatecsCashRegisterPlugin/article.md#installation)
4. [Features of work](#features-of-work)
5. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
6. [Changelog](#changelog)

### Requirements

To install the plugin, Syrve version 8.7 or higher are required.

### Description

Plugin developed for Poland region.\
Integration allows connect bank terminals via Elavon protocol to Syrve POS.

Plugin adds ability to create external payment method in Syrve Office with Elavon payment system. Integrational payment method allows SyrvePOS send bank details to print in a fiscal cheque, accordingly to Poland laws.

### Installation

Download [Resto.Front.Api.ElavonPaymentPlugin](https://downloads.syrve.online/plugins/Resto%20ElavonPayment/) plugin.

Create a directory Resto.Front.Api.ElavonPaymentPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

It will also be necessary to install a specialized driver to establish a connection with the terminal:

<div data-node="attachmentsGroup">
[IngenicoUSBDrivers_3.14_setup.zip](attachments/5d6f4ffe-e358-4bb9-8b4c-7be923120da3_IngenicoUSBDrivers_3.14_setup.zip)
[Setup_x86_1104 (1) (2).exe](attachments/be1b18c1-90bd-47a4-8f2f-a72fc7b88641_Setup_x86_1104%20%281%29%20%282%29.exe)
</div>

After installing the plugin, you will also need to enter the terminal's IP address in the plugin's configuration file. Enter it in the “TerminalIP” field.

You will also see the “IsSandbox” setting in the configuration file—this setting must be set to False.

### Features of work

The integration supports all payment system functions required by Polish law, as well as the reversal feature. Also, please note that after installing the plugin on the front end, you will see a “CheckConnection” button, which is used to verify the connection between the terminal and Syrve POS.

### Common issues and troubleshooting

Most issues may be related to the installation of the special Elavon driver, a copy of which can be downloaded from this article; it is located in the “Installing” section

As a rule, if you encounter errors while trying to install this driver, you will need to go to Control Panel > Add or Remove Programs, then find and remove all programs that include “Microsoft Visual” in their names. After that, install the driver. Once the driver is installed, you can go to the official Microsoft website to download and install Microsoft Visual. After installation, this will no longer affect the driver’s operation.

### Changelog

<div data-node="hintBlock" data-color="gray">

build 1.0.31 **[22 Aug 2026]**

</div>

- **[New feature  SOP-1150]** ElavonPayment: Improved connection of multiple terminals to one plugin.;

