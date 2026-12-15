# Resto.Front.Api.NovitusCashRegisterPlugin

1. [Requirements](https://pyrus.com/t#kb/article/QNSgS1ifQQW?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/QNSgS1ifQQW?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=3-installation)
4. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=4-setting-up-syrve-office-equipment)
5. [Features of work](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=5-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/documentation-template-QNSgS1ifQQW?h=7-changelog)

### Requirements

To use integration you must be at 9.3 Syrve version or higher.

### Description

Integration is used to configure the integration of Novitus cash register with the Syrve POS system in Poland.

### Installation

Download [Resto.Front.Api.NovitusCashRegisterPlugin](https://downloads.syrve.online/plugins/Resto%20NovitusCashRegister/) plugin.

Create a directory Resto.Front.Api.NovitusCashRegisterPlugin in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

To have the ability to connect with the cash register you must:

1. Press the button OK/menu on a cash register
2. Choose Ustawienia
3. Choose Konfiguracja
4. Choose Komunikacja
5. Choose Protokol komunikacji
6. Turn on XML mode

Add a cash register in "trading company settings"

### Setting up Syrve Office equipment

In Syrve Office (Administration - Equipment Settings), add Novitus cash register (the option to install the cash register will appear only after the plugin is installed) and configure it.

1. Select the connection type (COM or Ethernet).
2. Enter the connection information (address and port for Ethernet settings, or port and data transfer speed for COM settings).
3. Specify additional functions, which will be explained in the next section of this manual.
4. Specify the tax mapping and payment type mapping.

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

### Changelog

<div data-node="hintBlock" data-color="gray">

build 1.0.98 **[21 Aug 2026]**

</div>

- **[Bug fix  SOP-1186]** Novitus: Fix printing error with NIP for different orders;

<div data-node="hintBlock" data-color="gray">

build 1.0.94+dd0596f485 **[23 Jun 2026]**

</div>

- **[New feature  SOP-960]** Novitus: Finalizing the organization's details;

<div data-node="hintBlock" data-color="gray">

build 1.0.92+f537246c1a **[03 Jun 2026]**

</div>

- **[Bug fix  SOP-1073]** Novitus. Error in transferring taxes when paying with non-fiscal payment methods.;
- **[New feature  SOP-1078]** Novitus: Implement a parameter to disable printing of invoices to a fiscal device ;

<div data-node="hintBlock" data-color="gray">

build 1.0.90+d3cbd90ecd **[08 May 2026]**

</div>

- **[New feature  SOP-1049]** Novitus. Correction of the NIP checkbox in equipment settings;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.90 **[01 May 2026]**

</div>

- **[Bug fix  SOP-783]** Fixed incorrect printing of Polish characters on fiscal receipts: the character 'l' was being displayed as 'l';

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.87 **[17 Apr 2026]**

</div>

- **[Bug fix  SOP-1043]** Fixed an error that prevented closing an order when the FixedPriceMeal (Multi-item meal) option was active;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.86 **[16.04.26]**

</div>

- **[New feature  SOP-1022]** Implemented workflow with the NIP receipts, accordingly to the Polish legislation;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.83 **[11.03.26]**

</div>

- **[New feature  SOP-967]** Changes to the plugin that allow the cashier's name to be omitted from the receipt.

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.82 **[06 Jan 2026]**

</div>

- **[New feature  SOP-883]** When selling container items, a fiscal withdrawal receipt is now issued for the container purchase amount;
- **[New feature  SOP-882]** Container positions are now transferred in sales orders with the correct tax category instead of the modifier's tax category;

