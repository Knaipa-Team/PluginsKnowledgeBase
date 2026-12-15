# Resto.Front.Api.DatecsCashRegisterPlugin

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=4-installation)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=7-common-issues-and-troubleshooting)
8. [Invoices](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=7-invoices)
9. [Changelog](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=8-changelog)

### Requirements

To install the plugin, Syrve version 8.6 or higher are required.

### Description

The plugin is designed to interact with cash registrer Datecs FP-2000 in Bulgaria.

### Technical documentation

Preparing for work Read the document and make settings according to the information in it

[https://www.manualslib.com/manual/1060166/Datecs-Fp-2000.html?page=17#manual](https://www.manualslib.com/manual/1060166/Datecs-Fp-2000.html?page=17#manual) - Datecs FP-2000 Manual

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=ccfb0a18-a766-4af8-9fe8-a829b1e78c60">UI_Communication_protocol_FISCAL_PRINTERS_BP_EN.pdf</a>
</div>

- Datecs FP-2000 PROGRAMMING INTERFACE DESCRIPTION

### Installation

Download [Resto.Front.Api.DatecsCashRegister](https://downloads.syrve.online/plugins/Resto%20DatecsCashRegister/) plugin.

Create a directory Resto.Front.Api.DatecsCashRegister in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

It will also be necessary to install a specialized driver to establish a connection with the register:

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=1e8c8f79-9495-405e-9d84-56c8621871e3">FP3530_COM_Server_SETUP_2022_06_13_v3_0_0_11.exe</a>
</div>

### Setting up Syrve Office equipment

1. Launch Syrve POS. Launch Syrve Office
2. Equipment settings
3. Add new equipment - "Cash register"
4. Choose "Datecs Cash Register Driver"
5. Select the connection type and fill in the fields corresponding to the selected connection type
6. Configure payment types and registers and Tax categories relationship between Syrve and Datecs
7. Add the created equipment to Store settings

### Features of work

1. Using the "Fiscal Registrar Commands" button from the front interface, you can print a duplicate of the latest receipt, as well as run diagnostics of the fiscal registrar and print all diagnostic information.

<img src="https://files.pyrus.com/services/kb?Id=69cf85d8-f743-408c-ba36-e2de745023b7" alt="image.png" width="462" height="466">

1. The registrar supports payment and printing of invoices, which will be desckribed in the "Invoices" section.

### Common issues and troubleshooting

In case of any payment error, plugin error or error of the fiscal registrar during operation (loss of connection with the registrar, loss of power to the registrar), the check currently being processed will be cancelled.

### Invoices

There are two differend ways to procced invoice creating in the bulgarian region, using datecs cash register.

The choice of method depends on the “EnableBGeinvoice” setting in the Syrve POS configuration. If the setting is set to true, then to create invoices at this time, you will also need the Resto.Front.Api.InvoiceNumberingPlugin plugin, which will replace the invoice numbering system with the numbering system used in the Syrve App. For more information on using this plugin, please refer to the relevant article.

1. Below is presented the method used when enabled (true) settings.

1.1 To make an invoice you need to click "EINVOICE" button on the payment screen.

<img src="https://files.pyrus.com/services/kb?Id=1e9cac8d-994f-4f6c-bf2a-facd832e1e49" alt="image.png" width="1917" height="1079">

1.2 Enter the details for the new organization, or select one of the existing ones.

<img src="https://files.pyrus.com/services/kb?Id=375f5ea7-fa83-4b6d-b521-05fa469b244c" alt="image.png" width="1699" height="835">

1.3 Pay the order.

1. If “EnableBGeinvoice” setting in the Syrve POS configuration is "false" you\`ll face the second way to procced invoice in Bulgaria

2.1 To make an invoice you need to click "DETAILS" button on the payment screen.

<img src="https://files.pyrus.com/services/kb?Id=9108b86b-0771-44a9-ae0d-ab22f98f4e57" alt="image.png" width="1919" height="1079">

2.2 Enter the details for the new organization, or select one of the existing ones.

2.3 Pay the order.

2.4 You\`ll get the A4 format document, called Faktura, which is the second variant of the enabled invoice in Bulgaria.

### Changelog

<div data-node="hintBlock" data-color="gray">

build 1.0.135+69e93d8bea **[10 Aug 2026]**

</div>

- **[New feature  SOP-1136]** DatecsCashRegister: Implement a separate parameter for grouping dishes;

<div data-node="hintBlock" data-color="gray">

build 1.0.134+2032b1e515 **[20 Jul 2026]**

</div>

- **[Bug fix  SOP-1109]** DatecsCashRegister: Some checks were closed on the fiscal device non-fiscally;

<div data-node="hintBlock" data-color="gray">

**1.0.132 [24 Dec 2025]**

- Fixed issues with surcharges and dispaying payment types on fiscal reports;

</div>

