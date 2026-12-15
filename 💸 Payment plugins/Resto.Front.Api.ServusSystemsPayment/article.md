# Resto.Front.Api.ServusSystemsPayment

`Front.Api` `UA`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=3-technical-documentation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=8-features-of-work)
6. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=12-common-issues-and-troubleshooting)
7. [Changelog](https://pyrus.com/t#kb/article/restofrontapiservussystemspayment-TC8IfmTwBFV?h=13-changelog)

### **Requirements**

- Syrve version 8.7.7 and above;
- Install drivers if required;Proceed the link below to check whether your device needs drivers.

### **Description**

Plugin integrates the SSI payment system with SyrvePOS via JSON. It has various methods to perforrm payments, refunds, checking transaction for dublicate, sending the X\\Z report to print on selected SyrveOffice printer.

### **Technical documentation**

<div data-node="hintBlock" data-color="blue">

Integration protocole SSI JSON manual;

</div>

- [Official resource](https://www.ssi.com.ua/downloads), with drivers for some devices, manuals, protocole simulators etc.

### **Initial settings**

#### **Installation**

1. Turn off the SyrvePOS before deploying plugin;
2. Download archive with plugin;
3. Unblock the **.zip** file via File Properties —> Unblock checkbox;
4. Transfer all the files into created folder withing `..\Front\Plugins` directory;

#### **Configuration**

Open the configuration file and edit the values:

```
            <setting name="UseIpConnection" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="Ip" serializeAs="String">
                <value>192.168.0.83</value>
            </setting>
            <setting name="Port" serializeAs="String">
                <value>3000</value>
            </setting>
            <setting name="COM" serializeAs="String">
                <value>COM0</value>
            </setting>
            <setting name="UseMultiTerminal" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="DefaultMerchant" serializeAs="String">
                <value>123</value>
            </setting>
            <setting name="MultiTerminalSettings" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string></string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="PrintSlips" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="TimeOut" serializeAs="String">
                <value>00:01:00</value>
            </setting>
```

| **UseIpConnection** | Defines the connection method; |
| --- | --- |
| **Ip** | If the ***UseIpConnection=true***, define the local IP address of the bank terminal; |
| **Port** | If the ***UseIpConnection=true***, specify the TCP port; Usually **3000**; |
| **COM** | Enter the number of serial port of connected terminal; |
| **UseMultiTerminal** | Set ***true*** in case multiple terminals\\merchants are used; |
| **DefaultMerchant** | The Id of the primary merchant on bank terminal; |
| **PrintSlips** | Set ***true*** to send slips on Syrve Office group's **Reports printer**; |
| **TimeOut** | Retain the default value; On slower computers it may needed to set around 00:01:30 to prevent errors; |

#### **Setting up the Syrve Office payment method**

Before proceeding to the Syrve Office, launch the SyrvePOS with plugin installed to create entity on the server;

Then look for **Retail Sales —> Payment types —> Add...** button, set up payment type:

<img src="https://files.pyrus.com/services/kb?Id=e82e8c35-3551-48e6-afec-eeb677afc35c" alt="image.png" width="962" height="635">

Other settings, apart featured ones, are individual. They need to be set up in alignment of establishment needs;

### **Features of work**

#### **Multi-merchant settings**

If a single terminal has two or more merchants and both inteded for use, configure the \
`MultiTerminalSettings` field accordingly to the sample below:

```
<setting name="MultiTerminalSettings" serializeAs="Xml">
	<value>
		<ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
			<!--Repeat that string for each merchant-->
			<!--POS name in SyrveOffice|MerchantId|UseEthernet(value true or false)|IP Address(leave as 0 if COM is used)|TCP Port(leave as 0 if COM is used)|COM(leave as 0 if IP connection is used)-->
			<string>PosName1|IP0000000009207|true|192.168.0.83|3000|0</string>
			<string>PosName2|IT0000000009208|true|192.168.0.83|3000|0</string>
		</ArrayOfString>
	</value>
</setting>
```

In this scenario plugin will connect to one terminal, but payments and reports will be divided by merchants;

#### **Multi-terminal settings**

If there's two or more terminals, the `MultiTerminalSettings` should contain the information about all the terminals:

```
<setting name="MultiTerminalSettings" serializeAs="Xml">
	<value>
		<ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
			<!--POS name in SyrveOffice|MerchantId|UseEthernet(value true or false)|IP Address(leave as 0 if COM is used)|TCP Port(leave as 0 if COM is used)|COM(leave as 0 if IP connection is used)-->
			<!--Repeat that string for each terminal-->
			<string>PosName1|IP0000000009207|true|192.168.0.83|3000|0</string>
			<string>PosName2|IT0000000009208|false|0|0|4</string>
		</ArrayOfString>
	</value>
</setting>
```

In that case plugin will comunicate with two terminals;

#### **UI controls**

**Servus: Checking the connection**

The button triggers connection check with every connected terminal, and display the message with connection result.\
**Success:**

<img src="https://files.pyrus.com/services/kb?Id=6d0eeab9-eee2-476e-aa0b-682bd39d3ac8" alt="SyrvePOS.Net_omrXBq1scl.png" width="1920" height="1080">

**Failure:**

<img src="https://files.pyrus.com/services/kb?Id=13c05432-80a0-428c-8652-8532b69eeb94" alt="SyrvePOS.Net_2UTYQrAZzc.png" width="1920" height="1080">

**Servus: X-report**

Press the button to send an X-report(from all terminals in case several connected) to dedicated printer (Reports printer withing POS settings in SyrveOffice); If printer isn't selected, the result will appear in `virtual_printer.log`;

**Servus: Z-report**\
Prints report that closes the shift on terminal. To enable physical printing, printer needs to be selected as Reports printer in POS settings. If not - Z-report will appear in `virtual_printer.log`;\
\
This function is automatically called together with the till shift closure;

#### **Interaction with fiscal plugins**

To output bank details on the fiscal receipt (Checkbox or Artsoft) the latest versions of fiscal plugins is required, meaning that Syrve must be at version 9.3 or higher.

### **Common issues and troubleshooting**

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 1.0.36+dcb9a867cd **[21 Aug 2026]**

</div>

- **[Bug fix  SOP-1146]** ServusSystemsPayment: The plugin crashes when the terminal connection fails.;

<div data-node="hintBlock" data-color="gray">

build 1.0.33+2c4a1fde0e **[09 Apr 2026]**

</div>

- **[New feature  SOP-943]** Resto.Front.Api.ServusSystemsPaymentPlugin: Development of a plugin for working with a banking terminal;

<div data-node="hintBlock" data-color="gray">

build 1.0.32+d766d1d807 **[08 Apr 2026]**

</div>

- **[New feature  SOP-943]** Resto.Front.Api.ServusSystemsPaymentPlugin: Development of a plugin for working with a banking terminal;

<div data-node="hintBlock" data-color="gray">

build 1.0.30+25945aa9df **[08 Apr 2026]**

</div>

- **[New feature  SOP-943]** Resto.Front.Api.ServusSystemsPaymentPlugin: Development of a plugin for working with a banking terminal;

<div data-node="hintBlock" data-color="gray">

build 1.0.29+146bfccb27 **[06 Apr 2026]**

</div>

- **[New feature  SOP-943]** Resto.Front.Api.ServusSystemsPaymentPlugin: Development of a plugin for working with a banking terminal;

