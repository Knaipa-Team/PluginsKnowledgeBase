# Resto.Front.Api.VerifonePaymentPlugin

`Front.Api` `UA`\


1. [Requirements](https://pyrus.com/t#kb/article/KrPK1FFGyTH?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/KrPK1FFGyTH?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/KrPK1FFGyTH?h=3-installation)
5. [Initial setup](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=5-initial-setup)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=7-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=8-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=9-changelog)

### **Requirements**

To install the plugin, Syrve version 9.4 and API version v9 Preview7 are required.

### **Description**

The plugin integrates the bank terminals via posAPI (Castles Saturn 1000 and others) with SyrvePOS.

### **Technical documentation**

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=fa8ce605-4b5e-454c-9887-d34380a7cb09">posapi_ua_1_39.pdf</a>
</div>

- Integration protocole posAPI explanation;

### **Installation**

1. Download [Resto.Front.Api.VerifonePaymentPlugin](https://downloads.syrve.online/plugins/Resto%20VerifonePaymentPlugin/) plugin.
2. Make sure to unlock the arcive(.dll files) before deploying plugin.
3. Unpack the archive to the Front\\Plugins directory.

### **Initial setup**

#### **Plugin configuration**

```
	<setting name="UseEthernetConnection" serializeAs="String">
		<value>True</value>
	</setting>
	<setting name="IPAddress" serializeAs="String">
		<value>192.168.0.123:5001</value>
	</setting>
	<setting name="COM" serializeAs="String">
		<value>12</value>
	</setting>
	<setting name="TimeoutMinutes" serializeAs="String">
		<value>1</value>
	</setting>
	<setting name="PrinterReceipt" serializeAs="String">
		<value>False</value>
	</setting>
	<setting name="UsePOS_MAC_KEY" serializeAs="String">
		<value>True</value>
	</setting>
	<setting name="POS_MAC_KEY" serializeAs="String">
		<value>BC:6C:EE:BE:42:A8</value>
	</setting>
	<setting name="UseMultiTerminalMerchantId" serializeAs="String">
		<value>False</value>
	</setting>
	<setting name="MerchantId" serializeAs="String">
		<value>040020000000162</value>
	</setting>
```

<div data-node="hintBlock" data-color="blue">

**UseEthernetConnection**: true or false

</div>

	Enables or disables the connection via Wi-Fi\\Ethernet;

<div data-node="hintBlock" data-color="blue">

**IPAddress**: string value

</div>

	Enter the remote address to terminal with the port specified. Usually port is 5001, if it's not changed for specific purpose.

<div data-node="hintBlock" data-color="red">

	❗Make sure it's ping-able. Test is possible via powershell command:

```
Test-NetConnection -ComputerName 192.168.0.123 -Port 5001
```

	The successful response should look like that:

```
ComputerName     : 192.168.0.123
RemoteAddress    : 192.168.0.123
RemotePort       : 5001
InterfaceAlias   : Ethernet
SourceAddress    : 192.168.0.99
TcpTestSucceeded : True
```

</div>

<div data-node="hintBlock" data-color="blue">

**COM**: numeric value

</div>

	Enter the emulated terminal port in case of connection via COM.

<div data-node="hintBlock" data-color="blue">

**TimeoutMinutes**: numeric value

</div>

	This setting determines how long the plugin will wait for a response from the terminal. It's recommended to retain the default value.

<div data-node="hintBlock" data-color="blue">

**PrinterReceipt**: true or false

</div>

	Setting responsible for printing bank slips on the Syrve Office terminal

<div data-node="hintBlock" data-color="blue">

**UsePOS_MAC_KEY**: true or false

</div>

	This setting is configured when using the POS\_MAC\_KEY binding function. For normal operation without binding to POS\_MAC\_KEY, set the value to “False”.

<div data-node="hintBlock" data-color="blue">

**POS_MAC_KEY**: string value

</div>

	The mandatory setting if the previous setting is turned on. Please check with your bank for details of this setting and the POS\_MAC\_KEY itself.

<div data-node="hintBlock" data-color="blue">

**UseMultiTerminalMerchantId**: true or false

</div>

	If enabled - all the settings are ignored, plugin get settings from the [**MerchantIds**](https://pyrus.com/t#kb/article/restofrontapiverifonepaymentplugin-KrPK1FFGyTH?h=10-multiple-terminals-setup) field. Keep disabled if only one merhant\\terminal used.

<div data-node="hintBlock" data-color="blue">

**MerchantId**: string value

</div>

	Specify the main merchant. MechantID appear on the payment receipt or report, that's the only way to know.

#### **Creating the Syrve Office payment type**

	Once plugin is deployed, start the SyrvePOS. Then head to the Syrve Office\
**Retail sales—>Payment types—>Add...** and configure the payment type as following:

<img src="https://files.pyrus.com/services/kb?Id=b1d93008-8627-416b-9c99-7867e52f38c8" alt="image.png" width="955" height="560">

### **Features of work**

#### **UI controls**

	Integration adds the new buttons within SyrvePOS interface, here is explanation for some of them:

- Copy close day : Prints a copy of the last Z-report;
- Copy receipt by number : Input the number of receipt to print copy;
- Report by ... : Reports with variable categorization;
- Report close day : triggers the Z-report function on the terminal; Erases all the transactions from the terminal memory;
- Summary report : The X-report that shows current amount of transactions\\sales etc.

<img src="https://files.pyrus.com/services/kb?Id=097cfc3b-5174-49d8-8654-9c4e58e445f1" alt="Resto.Front.Main_ob55piIzHZ.png" width="1920" height="1056">

#### **Multiple terminals setup**

Once **UseMultiTerminalMerchantId** is activated, the **MerchantID** array should be edited:

```
	<setting name="MerchantIds" serializeAs="Xml">
		<value>
			<ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
				<string>C|040020000000162|false|12</string>
				<string>V|040020000000451|true|192.168.0.123:5001</string>
			</ArrayOfString>
		</value>
	</setting>
```

The **\<string>** tag has exact format:

```
Name of the Syrve Office CashRegistar | MerchantID | EthernetConnection: true or false | COM port or IP address
```

Follow that string to every terminal connected.

### **Common issues and troubleshooting**



### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9Preview7 build 1.0.26 **[21 May 2026]**

</div>

- **[New feature | SOP-981]** Implemented multiple terminals support with new parameter in config file;



