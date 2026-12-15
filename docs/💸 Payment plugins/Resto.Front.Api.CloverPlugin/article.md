# Resto.Front.Api.CloverPlugin

`Front.API` `UK`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapicloverplugin-GkpbjN48ruU?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapicloverplugin-GkpbjN48ruU?h=2-decription)
3. [Documentation](https://pyrus.com/t#kb/article/restofrontapicloverplugin-GkpbjN48ruU?h=3-documentation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapicloverplugin-GkpbjN48ruU?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapicloverplugin-GkpbjN48ruU?h=7-features-of-work)
6. Common issues and troubleshooting
7. Changelog

### **Requirements**

To use actual version of the integration, Syrve must be at version 8.7.7 or higher

### **Decription**

Integration meant to pair *Clover Flex* or *Clover Mini* card machines with SyrvePOS, via USB or IP connection; Allowing to create new payment type and proceed payments with the bank cards;

### Documentation

[Clover Dev Documentation](https://docs.clover.com/dev/docs/home#)

- Official development resourse provided by Clover;

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=a28ecde7-4908-4388-9edc-8ed26356c00d">Clover Integration Install &amp; Troubleshooting.pdf</a>
</div>

- Integration documentation;

### **Initial settings**

Set up Clover device by following the instruction above before installing plugin;

#### **Plugin installation**

1. Download [plugin](https://downloads.syrve.online/plugins/Resto%20Clover/release/V8/);
2. Unzip the archive content in the created `Resto.Front.Api.CloverPlugin` folder in \
`../Front/Plugins` directory;
3. Modify the configuration file:

<div data-node="hintBlock" data-color="orangeYellow">

Settings that does not affect the plugin functionality, but may needed for troubleshooting on the Clover side:

</div>

```
            <setting name="remoteApplicationId" serializeAs="String">
                <value>SWDEFOTWBD7XT.9MGLGMDLSYWTV</value>
            </setting>
            <setting name="posName" serializeAs="String">
                <value>My POS</value>
            </setting>
            <setting name="serialNumber" serializeAs="String">
                <value>Register 1</value>
            </setting>
```

| **remoteApplicationId** | Testing Environment: Use the value<br data-node="hardBreak">`SWDEFOTWBD7XT.9MGLGMDLSYWTV`<br>Production Environment: Use the value <br>`8W22DDN6G64J2.FJ3RSJTMH1T7J` |
| --- | --- |
| **posName** | Specify POS name(Could be obtained in a SyrveOffice or within SyrvePOS interface); |
| **serialNumber** | Serial number of Clover device; |

**Obtaining a serial number:**

	Open the *Setup* application from the main screen of the Clover device., Select the *Devices* section within the settings menu. The value beginning with a **#** symbol is the device serial number. To view this information, a login with full administrative rights is required.

<div data-node="hintBlock" data-color="orangeYellow">

Functional settings that affect plugin workflow:

</div>

```
<setting name="usb" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="DisableDuplicateChecking" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="DisableReceiptSelection" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="DisablePrinting" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="PrintReceiptOnPOS" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="template" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>[center bold]DevRestaurant</string>
                        <string>[center]3 Shortlands, Hammersmith, 4th</string>
                        <string>[center]Floor</string>
                        <string>Another string of receipt template</string>
                    </ArrayOfString>
                </value>
            </setting>
```

| **usb** | Set to **True** if the Clover device is connected via a physical USB port; |
| --- | --- |
| **DisableDuplicateChecking** | Set to **True** to prevent the device from checking if a transaction is a duplicate of a recent payment; |
| **DisableReceiptSelection** | Set to **True** to skip the receipt selection screen for the customer; |
| **DisablePrinting** | Set to **True** to stop the Clover device from printing any receipts locally; |
| **PrintReceiptOnPOS** | Set to **True** to route the printing of bank receipts to the **Syrve receipt printer** instead of the Clover device. |
| **template** | Use static text for fixed information;<br>Use placeholders in curly brackets, such as `{order}`, to automatically pull specific data from the **Syrve settings**; |

<div data-node="hintBlock" data-color="orangeYellow">

Settings that intends to be configurable within UI:

</div>

```
    <userSettings>
        <Resto.Front.Api.CloverPlugin.Properties.Settings>
            <setting name="endpoint" serializeAs="String">
                <value />
            </setting>
            <setting name="pairingAuthToken" serializeAs="String">
                <value />
            </setting>
        </Resto.Front.Api.CloverPlugin.Properties.Settings>
    </userSettings>
```

| endpoint | Enter the websocket endpoint from the Clover Network Pay Display;<br data-node="hardBreak">Example of Clover endpoint: `wss://192.168.1.140:12345/remote_pay`  |
| --- | --- |
| pairingAuthToken | The **Pairing Token** is generated automatically during the initial connection process with Clover device; |

#### **Setting up the Syrve Office equipment**

	To make payments with the Clover device, the appropriate payment method must be created;

<img src="https://files.pyrus.com/services/kb?Id=0997f8a3-ccd6-43f9-8c43-94f33ca43b95" alt="image.png" width="962" height="635">

1. Launch SyrvePOS and wait till plugin started;
2. Select the **External payment type**;
3. In **Non-cash type** choose **Clover**;

The remaining settings are user-dependant. Configure them according to the needs of establishment;

### **Features of work**





