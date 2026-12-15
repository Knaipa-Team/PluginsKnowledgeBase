# Resto.Front.Api.RoundingUAPlugin

`Front.API` `UA`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Installation](#installation)
4. [Features of work](#features-of-work)
5. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
6. [Changelog](#changelog)

### **Requirements**

To use actual vesion of the integration - Syrve must be version 8.7.7 or higher

### **Description**

This plugin is a solution for the Ukrainian region, designed to automate cash rounding within SyrvePOS in accordance with national currency standards.

### **Installation**

1. Turn off SyrvePOS before installing;
2. Download Plugin via [link](https://downloads.syrve.online/plugins/Resto%20RoundingUA/);
3. Unarchive files to ../Front/Plugins/Resto.Front.Api.RoundingUAPlugin/ directory;
4. Change the settings in **.config** file:

```xml
	<setting name="DebugMode" serializeAs="String">
		<value>True</value>
	</setting>
	<setting name="CashOnly" serializeAs="String">
		<value>True</value>
	</setting>
	<setting name="RoundingMode" serializeAs="String">
		<value>Mathematical</value>
	</setting>
	<setting name="RoundingPrecision" serializeAs="String">
		<value>ToHalf</value>
	</setting>
	<setting name="WhitelistOfNonCashPayments" serializeAs="Xml">
		<value>
			<ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
				<string>UAH*</string>
			</ArrayOfString>
		</value>
	</setting>
```

1. `CashOnly` - set true to only round cash payment method;
2. `RoundingMode` has three available options:\\
- **Mathematical** - Applies standard arithmetic rounding rules;\\
- **FavorGuest** - Rounds the total **down** in the customer’s favor;\\
- **FavorEstablishment** - Rounds the total **up** in the company’s favor;

<div data-node="hintBlock" data-color="red">

❗Ensure the selected rounding mode matches the fiscal registrar settings.

Typically, these devices are restricted to **Mathematical** logic;

</div>

1. `RoundingPrecision` offers three configurations:\\
- **ToTenths** - Rounds the total to the nearest **0.10**;\\
- **ToHalf**     - Rounds the total to the nearest **0.50**;\\
- **ToWhole** - Rounds the total to the nearest **whole number**;

<div data-node="hintBlock" data-color="red">

❗This configuration must be synchronized with the internal settings of the fiscal registrar to prevent errors;

</div>

### **Features of work**

#### **Rounding logic**

Cash payments always round to the nearest valid value, that may slightly change the final order total. For example, a dish priced at 100.00 may round to 100.05. According to Ukrainian legislation, this is the correct and required behavior for all cash transactions.

![image.png](attachments/8d80512a-c4ac-4a06-b70a-890b64194ed2_image.png)

#### **Sum validation**

The system validates cash entries and rejects invalid values with an error notification:

- With the **"ToTenths"** parameter:

![image.png](attachments/de756191-643f-4ea2-99ae-598987148c53_image.png)

And **"ToHalf"** parameter:

![image.png](attachments/c4a9fe88-4492-4bc0-b474-3f8ac88063f6_image.png)

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

*💡"The amounts don't match"* type of error\*\*

</div>

![image.png](attachments/11199837-cb8f-497e-a908-3e8fa92b67b2_image.png)

That error could occur both when paying and refunding order when using external cash register (e.g. Artsoft or Checkbox)

- Verify settings of the plugin's configation file;
- Configure the fiscal registrar's rounding logic to match plugin settings or deactivate it entirely to allow RoundingUA to manage calculations.

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 1.0.34 **[23 Oct 2026]**

</div>

- **[New feature  SOP-1276]** RoundingUA: Upgrade the plugin version to API V9.;

<div data-node="hintBlock" data-color="gray">

build 1.0.33 **[15 May 2026]**

</div>

- **[New feature  SOP-1008]** RoundingUA: Implement rounding for non-cash payment methods;

<div data-node="hintBlock" data-color="gray">

V9Preview7 build 1.0.31 **[01 Apr 2026]**

</div>

- **[Bugfix  SOP-994]** With the SOP-1001 changes, fixed a bug with rounding logic, when        order is separated between two cash registars;
- **[New feature  SOP-1001]** Implemented new rounding logic, now cash is rounded                regardless of the order in which it was added;

<div data-node="hintBlock" data-color="gray">

V9 Preview7 build 1.0.29 **[22 Dec 2025]**

</div>

- **[Improvement  SOP-864]** Upgraded the API version from V9 Preview4 to V9 Preview7;

