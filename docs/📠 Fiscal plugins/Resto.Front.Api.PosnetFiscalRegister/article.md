# Resto.Front.Api.PosnetFiscalRegister

1. [Requirements](https://pyrus.com/t#kb/article/QNSgS1ifQQW?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/QNSgS1ifQQW?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=3-installation)
4. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=4-setting-up-syrve-office-equipment)
5. [Features of work](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=5-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=7-changelog)

### Requirements

To use integration you must be at 8.7 Syrve version or higher (V8 API version).

To use integration on API V9 Preview6 Syrve version 9.3 is required.

### Description

Integration is used to configure the integration of POSNET cash register with the Syrve POS system in Poland.

### Installation

Download [Resto.Front.Api.PosnetFiscalRegister](https://downloads.syrve.online/plugins/Resto%20PosnetFiscalRegister/) plugin.

Create a directory Resto.Front.Api.PosnetFiscalRegister in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

### Setting up Syrve Office equipment

In Syrve Office (Administration - Equipment Settings), add POSNET (the option to install the cash register will appear only after the plugin is installed) and configure it.

1. Select the connection type (COM or Ethernet).
2. Enter the connection information (address and port for Ethernet settings, or port and data transfer speed for COM settings).
3. Specify additional functions, which will be explained in the next section of this manual.
4. Specify the tax mapping and payment type mapping.
5. Toggle the "Print NIP button" to add the appropriate UI button on payment screen.

<img src="https://files.pyrus.com/services/kb?Id=bfe10cc2-c5f4-4721-8a9c-8c956a7743b9" alt="image.png" width="469" height="704">

### Features of work

1. It is possible to print a confirmation of container sales by checking the 'Confirm container sales' box in the equipment settings.
2. It is possible to enable the customer screen mode by checking the 'Customer screen' box.
3. It is possible to enable and disable printing the payment method on the receipt when paying in cash. This is also controlled by a special checkbox in the equipment settings.
4. In the Printing timeout field, enter a value equal to the amount of time the receipt will be waiting to be printed between sending the print command and actually printing the receipt. As a rule, it is best to set a value between 6 and 8.
5. Check the 'Use invoice numbering' box if you need to print invoice numbers using a numbering machine.
6. It is possible to print invoices with payment due by a certain date.

To do this, enter the number of days for invoice payment in the VAT invoice due date field.

Also, create a specific payment type for such invoices and select it in the 'Payment type with due date setting' field.

In Poland, fiscal refunds at the cash register are prohibited, so all refunds on Syrve POS will trigger the printing of a non-fiscal receipt.

1. Fiscal cheque with NIP. To print cheque with NIP the apppropriate button must be selected;

<img src="https://files.pyrus.com/services/kb?Id=daa84a8a-b362-4721-a70a-959d8f687ccf" alt="image.png" width="1920" height="1080">

Documents with NIP are not stored in Syrve Web as fakturas.

### Changelog

<div data-node="hintBlock" data-color="gray">

build 1.0.167 **[07 Sep 2026]**

</div>

- **[Bug fix  SOP-1187]** Posnet: Fix printing error with NIP for different orders;

<div data-node="hintBlock" data-color="gray">

build 1.0.164+e95161d9c2 **[23 Jun 2026]**

</div>

- **[New feature  SOP-962]** Posnet: Finalizing the organization's details;

<div data-node="hintBlock" data-color="gray">

build 1.0.163+d3385f4723 **[03 Jun 2026]**

</div>

- **[New feature  SOP-1077]** Posnet: Implement a parameter to disable printing of invoices to a fiscal device ;

<div data-node="hintBlock" data-color="gray">

build 1.0.162+03fd68db4c **[05 May 2026]**

</div>

- **[New feature  SOP-1048]** POSNET. Correction of the NIP checkbox in equipment settings;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.161 **[16 Apr 2026]**

</div>

- **[New feature  SOP-982]** Changed the mechanics of printing packaging (containers) for invoices: packaging items are now printed as a separate receipt after the main invoice using the trpack command, as packaging is not subject to taxation;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.158 **[15.04.26]**

</div>

- **[New feature  SOP-1024]** Implemented prepayment support;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.156 **[14.04.26]**

</div>

- **[New feature  SOP-1020]** Added the ability to print fiscal receipts with NIP without sending them to the Faktura storage in Syrve Web;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.149 **[11.03.26]**

</div>

- **[New feature  SOP-968]** Changes to the plugin that allow the cashier's name to be omitted from the receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.148 **[01 Mar 2026]**

</div>

- **[New feature  SOP-971]** Localized the invoice payment due date label on the fiscal receipt: "Due by" is now displayed as "termin platnosci" on Polish-language systems;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.148 **[06 Feb 2026]**

</div>

- **[New feature  SOP-894]** Added support for selling products without a configured tax rate: instead of blocking the sale with an error, the plugin now substitutes tax rate E (0%) automatically;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.142 **[09 Jan 2026]**

</div>

- **[New feature  SOP-889]** When selling container items, a fiscal withdrawal receipt is now issued for the container purchase amount;
- **[New feature  SOP-888]** Container positions are now transferred in sales orders with the correct tax category instead of the modifier's tax category;

