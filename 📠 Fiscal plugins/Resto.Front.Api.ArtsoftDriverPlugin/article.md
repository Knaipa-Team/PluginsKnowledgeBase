# Resto.Front.Api.ArtsoftDriverPlugin

`Front.API` `UA`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=2-description)
3. [Technical docmentation](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=4-installation)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=8-changelog)

### **Requirements**

- To use actual version of the integration Syrve must be at version 9.3.6 or higher;
- Artsoft driver must be installed, activated with license and could be connected to Delphi;

### **Description**

Integration helps connect Syrve POS with Artsoft fiscal driver, allows to work with:

- Datecs
- Excellio
- KBM
- Maria
- KCT
- MINI-T, MINI-FP
- MG
- FP

and others fiscal registars. All supported models can be found both in official Artsoft store and technical documentation.

Plugin adds functionality to create and set Artsoft cash registar for work as equipment in Syrve Office;

### **Technical documentation**

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=1389f3fa-a641-4b23-8410-b7e58a6a1973">ArtSoftFiscalPrinter.pdf</a>
</div>

- Technical documentation provided by Artsoft for driver version **7.3** **[Feb 2026]**;

### **Installation**

1. Turn off SyrvePOS before installing;
2. Download archive with [ArtsoftDriverPlugin](https://downloads.syrve.online/plugins/ArtSoftDriverPlugin/);
3. Move files from archive to *"Resto.Front.Api.ArtsoftDriverPlugin"* folder, that has to be created in **../Front/Plugins/** directory
4. Configuration file doesn't have to be modified;
5. Lauch SyrvePOS; Plugin must create *"Artsoft Cash RegistarDriver"* entity on server;

### **Setting up Syrve Office equipment**

In Syrve Office, go to **Administration>Equipment settings,** then add a device with name *"Artsoft Cash Registar Driver"*;

**In "Advanced settings":**

1. `Connection Type` Select the preferred communication protocol (COM or TCP/IP);
2. If using a COM connection, specify the designated `COM Port number`.
3. When ruunning TCP/IP Connection - enter the `IP Address` and `IP Port` in the dedicated fields;
4. Select your specific `FCR (Fiscal Cash Registrar) model` from the dropdown list;
5. In a `Bank card with details` field enter the exact names of payment methods for which bank details should be printed on the receipt;

<img src="https://files.pyrus.com/services/kb?Id=e871863e-a2ee-4f87-969d-dfe71f5c702c" alt="image.png" width="442" height="639">

To complete the default Cash Registar configuration enter: *Device name, Cash registar number, Tax categories, Payment methods registars in agreement with Checkbox Kasa Manager profile settings;*

Then proceed to **Administration>Store settings>"Group Name"** and select created Artsoft cash registar in **Point of sales**;

### **Features of work**

Things to know to work with FR "Maria", that cannot be resolved on plugin's side:



- **Inactivity Timeout:** When using a TCP/IP connection, if no sales are processed for 20 minutes, the Maria registrar enters sleep mode, demanding a restart to complete order;
- **Prepayment Support:** In accordance with [Artsoft’s official specifications](https://pyrus.com/t#kb/article/restofrontapiartsoftdriverplugin-H5nqbltoqyg?h=3-technical-documentation), prepayment transactions are unsupported by this hardware.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡An error happens while paying order\\closing or open till shift\\printing X-report etc.**

</div>

<img src="https://files.pyrus.com/services/kb?Id=dad9ede2-ec00-443c-bbc4-bfa6079e3aa6" alt="image.png" width="1920" height="1080">

- Connection error: Ensure that COM port is not not occupied by another program(e.g. Delphi\\FR Utility); Check the Ethernet cable both in FR and PC; Is IP adress correct(in Syrve Office settings);
- Plugin didn't started: corrupted files, too old\\new version;

<div data-node="hintBlock" data-color="gray">

**💡Order closed in FR with incorrect payment method**

</div>

- Set payment method registers in Syrve Office equipments;

<div data-node="hintBlock" data-color="gray">

**💡An error happens while paying order**

</div>

<img src="https://files.pyrus.com/services/kb?Id=d07609c3-49d6-458c-b9c1-3eae47098aba" alt="image.png" width="1920" height="1080">

- Select and apply tax rates to all dishes that included in price list;
- Set correct tax rates in Syrve Office equipment settings, accordingly to Fiscal Registar settings;

<div data-node="hintBlock" data-color="gray">

**💡An error happens when paying order with BankCard\\BankCard with bank details:**

</div>

<img src="https://files.pyrus.com/services/kb?Id=254890ff-aaf1-4164-99ff-ffee12eaef72" alt="image.png" width="1920" height="1080">

- Go to Advanced settings of problem Cash Registar and ensure that field "Bank card with details" filled correctly;

<div data-node="hintBlock" data-color="gray">

**💡An error occurs while performing any actions:**

</div>

<img src="https://files.pyrus.com/services/kb?Id=3d7ad0fb-7ab1-401e-a608-c9f0fb4eb3d3" alt="image.png" width="1920" height="1080">

- No paper in fiscal registar;
- Fiscal registar is locked and need to be unlocked by fiscal specialist;
- Fiscal shift was opened for too long and needs to be reopened;
- Customer screen(mandatory to connect if using Maria fiscal registar) isn't connected;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.51 **[11 Mar 2026]**

</div>

- **[Improvement | SOP-931]** Enhanced the method of getting information from the payment system plugins, improving accuracy of the bank details displayed on the fiscal receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.47 **[26 Feb 2026]**

</div>

- **[New feature | SOP-860]** Added new setting allowing to remove information about order number and table in the fiscal cheque, since that information is unneccessary according to the ukrainian legislation;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.42 **[20 Feb 2026]**

</div>

- **[Bugfix | SOP-963]** Adapted information that plugin send while closing order to the Artsoft driver (7.3) requirements;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.38 **[15 Jan 2026]**

</div>

- **[Bugfix | SOP-695]** Fixed error of fiscal registar caused by closing orders with non-integrated payment methods;
- **[New feature]** Updated the configuration logic for integrated payment methods. Field `Bank cards without details` has been replaced with `Bank cards with details`.



