# Resto.Front.Api.GlobalPay

`Front.Api` `UK`



1. [Requirements](#requirements)
2. [Description](#description)
3. [Documentation](#documentation)
4. [Installation](#installation)
5. [Initial settings](#initial-settings)
6. [Features of work](#features-of-work)
7. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
8. [Changelog](#changelog)

### **Requirements**

To use the integration Syrve must be at version 8.7.7 and higher;

Ingenico drivers should be installed:

<div data-node="attachmentsGroup">
[USBdriver.7z](attachments/a5b93b61-cdb2-4990-bd50-bae4c9b049aa_USBdriver.7z)
</div>

### **Description**

The integration provides the connection between Ingenico bank terminals, using the GlobalPay payment system;

Supported models decriben in the Ingenico driver user guide.

### **Documentation**

<div data-node="hintBlock" data-color="blue">

<div data-node="attachmentsGroup">
[EPoS Interface for TMS TetraTelium.pdf](attachments/34bc6f04-8ed8-4dba-b128-3f3c9212d817_EPoS%20Interface%20for%20TMS%20TetraTelium.pdf)
</div>

- Communication protocol document;

</div>

<div data-node="hintBlock" data-color="blue">

<div data-node="attachmentsGroup">
[RN_PCL_Windows_2.28.1.pdf](attachments/486a2d43-989e-4558-b5d1-2103f123faef_RN_PCL_Windows_2.28.1.pdf)
</div>

- PCL addon explanation;

</div>

### **Installation**

1. Turn off the SyrvePOS before installing;
2. Download the [plugin](https://downloads.syrve.online/plugins/Resto%20GlobalPay/);
3. Unlock the archive with plugin (File properties —> "Unlock" checkbox);
4. Create folder in ..\\Front\\Plugin directory and deploy all the files here;

### **Initial settings**

#### **Configuration file**

```
 <setting name="LocalPort" serializeAs="String">
    <value>20100</value>
   </setting>
   <setting name="Currency" serializeAs="String">
    <value>826</value>
   </setting>
   <setting name="CafeSessionClosingReport" serializeAs="String">
    <value>True</value>
   </setting>
   <setting name="EposNumber" serializeAs="String">
    <value>1</value>
   </setting>
   <setting name="ComPort" serializeAs="String">
    <value>7</value>
   </setting>
   <setting name="LogPath" serializeAs="String">
    <value />
   </setting>
   <setting name="PrintTwice" serializeAs="String">
    <value>True</value>
   </setting>
   <setting name="ErrorCheque" serializeAs="String">
    <value>********************
Order {order} 
Table {table}
Opened {date}
Transaction declined.
Order has not been paid.
********************</value>
   </setting>
   <setting name="EnableLogs" serializeAs="String">
    <value>False</value>
   </setting>
   <setting name="Timeout" serializeAs="String">
    <value>240</value>
   </setting>
   <setting name="PrintReceipt" serializeAs="String">
    <value>True</value>
   </setting>
```

| **LocalPort** | Local connection port; Recommended to keep default. |
| --- | --- |
| **Currency** | Numeric ISO code for the transaction currency. |
| **CafeSessionClosingReport** | Prints terminal summary report when the till shift closure. |
| **EposNumber** | Unique identifier assigned to the physical terminal. |
| **ComPort** | COM port used for hardware communication. |
| **LogPath** | Storage directory for GlobalPay activity logs. |
| **PrintTwice** | Automatically prints a duplicate copy of sales receipts. |
| **ErrorCheque** | Text template for receipts printed during failures. |
| **EnableLogs** | Activates data logging for GlobalPay. |
| **Timeout** | Maximum time allowed for terminal response in seconds. |
| **PrintReceipt** | Controls physical receipt printing; |

#### **Payment method setup**



Head to the **Syrve Office —> Retail Sales —> Payment types —> Add...** then configure payment method as following:

![image.png](attachments/4610697f-ce8c-477f-a2be-81bcf5842938_image.png)

The specified is the crucial parameters, others could be configured accordingly to the restaurant needs;

### **Features of work**

**UI controls**

Plugin adds the new button to **PLUGINS** window: Global Pay - End of day.\
That fuction triggers summary report printing.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

💡**Plugin cannot load**

</div>

- Verify that the **.dll** files are unlocked;

<div data-node="hintBlock" data-color="gray">

💡**Unable to open the selected port**

</div>

![image.png](attachments/705b04a0-b6b8-4217-ba21-cb588ebc767c_image.png)

There's a few things to verify:

- If the Ingenico driver installed;
- Serial port number support (e.g. **CP210x USB to UART Bridge VCP Drivers** are missing);
- Connection cabble corrupted;

### **Changelog**



