# Resto.Front.Api.T88InvoiceService

`Front.API` `RS`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=3-technical-documentation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=8-features-of-work)
6. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=9-common-issues-and-troubleshooting)
7. [Changelog](https://pyrus.com/t#kb/article/restofrontapit88invoiceservice-KnSGk5HBGwa?h=10-changelog)

### **Requirements**

Integration requires:

1. Syrve version 9.4.6 or higher;
2. Installed and configured 88LPFR service;

### **Description**

The plugin transfers receipts from SyrvePOS to the 88LPFR service for tax processing.

It connects to a virtual cash register and sends orders to 88LPFR, where they are stored and reported to the tax authorities.

### **Technical documentation**

Documentation list provided by vendor:

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=1c499e72-dd54-4108-a496-b2017844f4e6">Technical-Documentation.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=a8149294-506a-48b0-b633-f1168982e44a">Fiscal invocie in 4 streps - Fiscal law Serbia 2022.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=16776933-648b-41b6-a814-4895f54abb3e">HTTP Creator - ENG.PDF</a>
</div>

- Alternative for **Techincal-Documentation** file is [web-resource](https://tap.sandbox.suf.purs.gov.rs/help/view/388044557/Technical-Documentation/en-US);

### **Initial settings**

#### **Installation**

1. Turn off the SyrvePOS;
2. Proceed via [link](https://downloads.syrve.online/plugins/Resto%20T88InvoiceService/) to download plugin;
3. Unzip the plugin folder in the **..\\Front\\Plugins** directory;

#### **Configuration file**

	Edit the values in **.config** file:

```
      <setting name="Host" serializeAs="String">
          <value>https://db7c8bcf7f5c.ngrok-free.app</value>
      </setting>
      <setting name="Port" serializeAs="String">
          <value>443</value>
      </setting>
```

| Host | The address for the T88 service; |
| --- | --- |
| Port | The connection port number; |

Both values can be found in the T88 service settings:

<img src="https://files.pyrus.com/services/kb?Id=d9893e24-cafc-4c8c-a0c6-67fcb41797ab" alt="_QCupubqowo.png" width="584" height="641">

```xml
      <setting name="Vats" serializeAs="Xml">
          <value>
              <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                  <string>vatA - A</string>
              </ArrayOfString>
          </value>
      </setting>
```

	Add the string parameter for each dedicated tax rate; Match it accordingly to sample:

```xml
<string>Tax rate name in Syrve office - Tax rate letter from T88</string>
```

Proceed to payment types mapping setting:

```
      <setting name="PaymentTypes" serializeAs="Xml">
          <value>
              <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                  <string>Cash - 1</string>
                  <string>Visa - 2</string>
              </ArrayOfString>
          </value>
      </setting>
```

Match the **payment types name of Syrve Office** with the **numbers of payment means**:

- 1 - Cash;
- 2 - BankCards;

Unmatched payment types will automatically appear as *Other cashless type*;

```
      <setting name="DefaultVat" serializeAs="String">
          <value>B</value>
      </setting>
```

The **DefaultVat** will be used when a tax rate isn't applied to dish in Syrve Office;

```
	<setting name="PinCode" serializeAs="String">
		<value>6612</value>
	</setting>
```

Enter the Pin code(4 numeric characters) for the T88 LPFR service activation.

```
	<setting name="ESIRNumber" serializeAs="String">
		<value>7634</value>
	</setting>
```

Enter the register number of your company. That value will appear in the header of fiscal receipt in T88 LPFR.

#### **Setting up the Syrve Office equipment**

	To finish the setup, go to **Administration>Group settings>Points of sale** and select the Virtual Cash Register.\
	The plugin automatically sends finished orders from the register to the T88 LPFR Invoice Service, once configuration file filled correctly and the connection established.

### **Features of work**



### **Common issues and troubleshooting**



### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9 Preview7 build 1.0.125 **[18 Mar 2026]**

</div>

- **[New feature | SOP-950]** Implemented dish summary logic, that consolidates identical items within a single order into a unified line, significantly reducing paper consumption for large orders;

<div data-node="hintBlock" data-color="gray">

V9 Preview7 build 1.0.113 **[6 Mar 2026]**

</div>

- **[Improvement | SOP-839]** Plugin refactoring was made to improve overall performance;

<div data-node="hintBlock" data-color="gray">

V9 Preview7 build 1.0.97 **[11 Feb 2026]**

</div>

- **[Improvement | SOP-874]** Enhanced tax mapping to allow different tax rates for different order types via Store Settings.



