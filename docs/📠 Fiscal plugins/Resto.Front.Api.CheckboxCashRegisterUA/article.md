# Resto.Front.Api.CheckboxCashRegisterUA

`Front.API` `UA`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=4-installation)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapicheckboxcashregisterua-QaV1zkJXsBu?h=8-changelog)

### **Requirements**

- To use the actual version of the integration, SyrvePOS must be at version 9.5.6 or higher that supports API V9;
- Checkbox Kasa Manager must be installed on PC and have a valid license;

### **Description**

Integration is used to establish connection between Checkbox Kasa Manager and Syrve POS in Ukraine region.

Plugin allows to add and configure Checkbox cash registar as equipment in Syrve Office, connect it with Syrve POS.

### **Technical documentation**

Set up your device according to information in Checkbox technical documentation can be accessed via provided [WikiCheckbox ](https://wiki.checkbox.ua/uk/app/pc/kasa_manager_0_3_X)resource.

### **Installation**

1. Turn off Syrve POS before deploying plugin;
2. Download archive with [CheckboxCashRegisterUA](https://downloads.syrve.online/plugins/Resto%20CheckBoxCashRegisterUA/);
3. Move files from archive to *"Resto.Front.Api.CheckboxCashRegisterUA"* folder, that must be created in **../Front/Plugins/** directory;
4. Modify the configuration file of plugin:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
	<configSections>
		<sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
			<section name="Resto.Front.Api.CheckBoxCashRegisterUA.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
		</sectionGroup>
	</configSections>
	<applicationSettings>
		<Resto.Front.Api.CheckBoxCashRegisterUA.Properties.Settings>
			<setting name="KassaServer" serializeAs="String">
				<value>https://api.checkbox.ua/api/v1/</value>
			</setting>
			<setting name="APIKey" serializeAs="String">
				<value></value>
			</setting>
			<setting name="HideTableNumSign" serializeAs="String">
				<value>False</value>
			</setting>
			<setting name="HideOrderNumSign" serializeAs="String">
				<value>False</value>
			</setting>
			<setting name="CheckBoxConfigPath" serializeAs="String">
				<value></value>
			</setting>
		</Resto.Front.Api.CheckBoxCashRegisterUA.Properties.Settings>
	</applicationSettings>
</configuration>
```

- Fill the field with licence key from Checkbox Kasa Manager or personal Checkbox account;

> Example

```
<setting name="APIKey" serializeAs="String">
	<value>test1a2b3c4d5e6f7a8b9c0d1e2f</value>
</setting>
```

- Enter path to your Kasa Manager profile *config.json*;

> Example

```xml
<setting name="CheckBoxConfigPath" serializeAs="String">
	<value>C:\checkbox.kasa.manager\profiles\TEST859494\config.json</value>
</setting>
```

<div data-node="hintBlock" data-color="red">

❗If several profiles(cash registars) used - the one with taxes must be specified in plugin's config;

</div>

1. Lauch SyrvePOS; Plugin must create "CheckBox CashRegister (UA)" entity on server;

### **Setting up Syrve Office equipment**

To configure device, go to Administration>Equipment settings, add a device with name "CheckBox CashRegister (UA)";

**Initial settings:**

**Connection interface**  Choose "LAN" as a connection interface; \
---  --- \
**IP address**, **IP port**  Enter the "IP adress" and "IP port"; Get it from your profile settings in Kasa Manage; \
**Payment types with bank details**  Specify payment method that implies printing bank details in fiscal cheque' \
Sending a chek  **Disabled:** the email/SMS sendingbutton state resets to default after each order.\
**Enabled:** the button state is remembered from the previous order and applied automatically to the next one.

<img src="https://files.pyrus.com/services/kb?Id=4c2c2640-01be-40fa-9fbd-30f0bf35cb80" alt="image.png" width="436" height="372">

*After completing steps above do default Cash Registar configuration: Device name, Cash registar number, Tax categories, Payment methods registers in agreement with Checkbox Kasa Manager profile settings;*

<div data-node="hintBlock" data-color="red">

❗When adding a new fiscal device, the Port field is empty (default 0) by default. Make sure to set the correct port value from your Kasa Manager profile before operating.

Payment types and Tax categories default to Default until configured.

</div>

Proceed to **Administration>Store settings>"Group Name"** and select created Checkbox cash registar in **Point of sales**;

### **Features of work**

<div data-node="hintBlock" data-color="greenBlue">

#### Bank details in recipt

</div>

- If you set up payment method for printing bank details - fiscal cheque will contain bank details:

<img src="https://files.pyrus.com/services/kb?Id=b5e7a6d5-0545-4bd4-89c6-01a77ca2af25" alt="image.png" width="260" height="373">

<div data-node="hintBlock" data-color="greenBlue">

#### **Fiscal receipt number recording**

</div>

The plugin records the fiscal receipt number as an alphanumeric string in SyrvePOS.

<img src="https://files.pyrus.com/services/kb?Id=d2d00411-ef57-48be-8aaf-675519d83ef5" alt="image.png" width="1920" height="1080">

This allows precise matching between the PRRO fiscal receipt and the SyrvePOS order.

<img src="https://files.pyrus.com/services/kb?Id=1be188f6-830c-474b-a93c-bb60a85ce716" alt="image.png" width="348" height="578">

Also that number could be observed in OLAP report in Syrve Office.

<img src="https://files.pyrus.com/services/kb?Id=379dac42-bb22-437c-8ff4-9fed073f703c" alt="image.png" width="1653" height="954">

<div data-node="hintBlock" data-color="gray">

**HOW TO ENABLE**

</div>

Go to the Checkbox Kasa Manager settings and enable that setting.\
If disabled, the Receipt No. field will be as integer value.

<img src="https://files.pyrus.com/services/kb?Id=9e99f75d-08c2-4a3c-a489-4142d700ed54" alt="image.png" width="800" height="600">

<div data-node="hintBlock" data-color="greenBlue">

#### Selecting a method for receiving a fiscal receipt

</div>

If the plugin started successfully, two UI buttons appear on the payment screen:r.

• Print receipt - toggles physical printing of the paper receipt.

<img src="https://files.pyrus.com/services/kb?Id=2958450c-f2b9-4b6b-bc50-3d7faca11b29" alt="image.png" width="1920" height="1080">

If Print receipt is toggled on, the paper receipt will be printed (on a printer specified in the Checkbox print parameters). If there is no need to print the receipt, this button can be untoggled.

<div data-node="hintBlock" data-color="red">

❗Even when **Print receipt** is disabled, all fiscal documents are automatically archived both on the Checkbox servers and locally within the `ProfileFolder\files_printer` directory;

If neccessary - it's possible to reprint the document.

</div>

- **Mehod of receipt retrieval** allows sending the fiscal receipt to an email address or phone number.

<img src="https://files.pyrus.com/services/kb?Id=d0ecad84-d27b-481b-8b4e-fba769767311" alt="image.png" width="1920" height="1080">

When a guest is selected for the order and Email/Phone number are filled in the contractor's card, they will appear pre-filled in the input window.

<img src="https://files.pyrus.com/services/kb?Id=e8bf8020-1ccf-49e2-ad3c-4c111a7fadbf" alt="image.png" width="1920" height="1080">

The input fields validate entered data. If invalid information is entered, an error popup will appear.

<img src="https://files.pyrus.com/services/kb?Id=b5eeb33a-0cc2-4408-bb1a-200fe369ec34" alt="image.png" width="1920" height="1080">

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡An error occurs while paying order\\opening till shift\\printing X-report**

</div>

<img src="https://files.pyrus.com/services/kb?Id=758fb90f-a6d8-4230-b2c4-23d65fb1384e" alt="image.png" width="1920" height="1080">

As error says, there is no connection to device, most common reasons:

- Checkbox Kasa Manager isn't lauched;
- Checkbox Kasa Manager has problem with lauching;
- Plugin files corrupted;
- Path to Kasa Manager configuration file changed;
- License key incorrect or changed;

<div data-node="hintBlock" data-color="gray">

**💡"Cash amount changed by ... instead of expected ..."**

</div>

<img src="https://files.pyrus.com/services/kb?Id=47e40276-8461-4d50-ad24-f5ea1fd14814" alt="image.png" width="1920" height="1080">

- Check and set correct payment methods registers in Advanced settings of cash registar;
- Data exchange\\connection error: try to refund order in Checkbox Kasa Manager and pay order in SyrvePOS again;

If the difference in decimals, check the rounding settings: in SyrveOffice or RoundingUA plugin configuration; Set up accordingly to Checkbox settings;

<div data-node="hintBlock" data-color="gray">

💡"Unable to create a transaction with these details"

</div>

<img src="https://files.pyrus.com/services/kb?Id=6fd712ed-c78e-49f1-8379-8705a1592893" alt="SyrvePOS.Net_8RP61JzZ1T.png" width="1920" height="1080">

That error appears when the integration payment method is used (PrivatBank, ECR etc.) with outdated version of Checkbox Kasa Manager or CheckboxCashRegister plugin;

To solve issue:

- Update the Checkbox Kasa Manager application;
- Use the latest version of the CheckboxCashRegister plugin;

<div data-node="hintBlock" data-color="gray">

💡 Order cannot be closed — payment type or tax mapping not configured

</div>

- If an External payment type has no mapping configured, the plugin will display a notification and prevent the order from being sent to the fiscal device.

**Solution:** Configure the payment type mapping in Equipment settings > Payment types and registers.

- If a tax category for a dish is not configured, the plugin will display a notification and prevent the order from being closed.

**Solution:** Assign the correct tax category to the dish or configure the Tax categories mapping in the equipment settings.

<div data-node="hintBlock" data-color="red">

❗Custom payment types based on the built-in Bank card type do not require explicit mapping and will be processed correctly without configuration.

</div>

<div data-node="hintBlock" data-color="gray">

**💡Error message appears: "Failed to get taxes\\settings from Checkbox API..."**

</div>

- Entered wrong profile(without taxes) in configuration file;
- Checkbox API is unreachable for some reasons:
    - Verify that your PC can reach `checkbox.api.ua` and `checkbox.api.in.ua` domens;
    - Try to enter the DNS in the Windows Network settings (e.g. Cisco OpenDNS **208.67.222.222**);

After the actions above are done, restart both SyrvePOS and Checkbox Kasa Manager.

<div data-node="hintBlock" data-color="gray">

**💡Error message appers: "Unknown tax rate..."**

</div>

- Taxes aren't exist in Checkbox Kasa Manager;
- Tax rate isn't specified to dish;
- Tax rates aren't set up correctly in Advanced settings of cash registar;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 2.1.112 **[28 Sep 2026]**

</div>

- **[New feature  SOP-1129]** CheckBoxCashRegisterUA: Improvements to prepayment functionality;

<div data-node="hintBlock" data-color="gray">

build 2.1.108 **[21 Aug 2026]**

</div>

- **[New feature  SOP-1149]** CheckBox: Change the logic of the check duplicate mechanism;

<div data-node="hintBlock" data-color="gray">

build 2.1.109+9927b68bcf **[19 Aug 2026]**

</div>

- **[Bug fix  SOP-1177]** CheckBoxCashRegisterUA: Change order ID from CheckTaskId to OrderId on close;

<div data-node="hintBlock" data-color="gray">

build 2.1.107+4fb913219f **[20 Jul 2026]**

</div>

- **[New feature  SOP-1099]** CheckBox: Implementation of passing the Syrve order ID to the CheckBox;

<div data-node="hintBlock" data-color="gray">

V9 build 2.1.100 **[26 May 2026]**

</div>

- **[New feature  SOP-1032]** Changed fiscal receipt number recording from integer to alphanumeric string format.
- **[New feature  SOP-1036]** Added "Sending a check" setting to equipment configuration. When enabled (default), the email/SMS button resets after each order. When disabled, the button state persists across orders based on the last cashier selection.
- **[Improvement  SOP-1037]** General quality of life improvements were made:
    - Removed unused settings from the equipment configuration.
    - New fiscal devices are now created with an empty Port field (default 0) to prevent misconfiguration.
    - Added validation that prevents order closure when External payment type mapping or tax category is set to Default.

It's making the technical support's work easier and reduces chance of mistake in configuration.

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build. 2.1.96 **[14 May 2026]**

</div>

- **[Improvement  SOP-1007]** Removed unneccessary information from fiscal receipt;
- **[Bugfix  SOP-1044]** Duplicate of excise marks in fiscal receipt fixed;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.93 **[19 Mar 2026]**

</div>

- **[New feature  SOP-980]** Enhanced logic of fiscal receipt retrieval, making sending cheque to the email or phone more comfortable; Added new toggle "Print receipt", allowing to skip physical print of receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.86 **[11 Mar 2026]**

</div>

- **[Improvement  SOP-931]** Changed logic of getting bank details from the payment plugins to ensure accuracy of the bank details displayed on the fiscal receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.79  Preview4 build 2.1.81 **[02 Feb 2026]**

</div>

- **[New feature  SOP-915]** Changed methods of triggering the\
`Sendind receipt via SMS/Email` function;
- **[New feature  SOP-919]** After Checkbox Kasa Manager update, that introduced rounding in Checkbox - the SOP-868 changes were reverted;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.76  Preview4 build 2.1.78 **[31 Dec 2025]**

</div>

- **[Bugfix]** `Enable rounding` setting localization fix;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.75 **[31 Dec 2025]**

</div>

- **[Bugfix  SOP-870]** Resolved an issue preventing orders from closing when using combined payment methods;
- **[New feature  SOP-868]** Implemented "Enable rounding" setting to manage Checkbox rounding preferences;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.1.71  V9 Preview4 build 2.1.70 **[17 Dec 2025]**

</div>

- **[Bugfix  SOP-867]** Corrected payment methods mapping;

