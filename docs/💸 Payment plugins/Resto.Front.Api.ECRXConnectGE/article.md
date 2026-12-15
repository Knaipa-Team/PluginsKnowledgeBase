# Resto.Front.Api.ECRXConnectGE

`Front.API` `GE`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [Installation and initial configuration](#installation-and-initial-configuration)
5. [Features of work](#features-of-work)
6. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
7. [Changelog](#changelog)

### **Requirements**

To use integration Syrve version has to be 9.4 or higher

Ingenico driver to work with the RestX library

<div data-node="attachmentsGroup">
[Ingenico driver v3.38.zip](attachments/564c9428-ec5e-4910-95f7-3139f0d080f4_Ingenico%20driver%20v3.38.zip)
</div>

### **Description**

The integration for the Georgian region. Plugin connects to the ECRCommX service via http, what allows to interact with the terminals.

Service uses RestX components and sends commands to terminal via JSON.

### **Technical documentation**

RestX documentation provided by Ashburn International:

<div data-node="attachmentsGroup">
[Translink REST xConnect API reference EN - v1.0.9.pdf](attachments/1b35f020-9cdf-4970-bb35-548e4b181d5d_Translink%20REST%20xConnect%20API%20reference%20EN%20-%20v1.0.9.pdf)
</div>

### **Installation and initial configuration**

1. Download [plugin](https://downloads.syrve.online/plugins/Resto%20ECRXConnectGE/);
2. Unzip the archive content in folder within `../Front/Plugins` directory;
3. Start the plugin and open Syrve Office

Head to the **Syrve Office>Payment Types**, then add payment method with following configuration;

![image.png](attachments/d1006dbf-354f-467a-a326-9a5d84113ba4_image.png)

Create the payment method for each bank terminal intended for use;

<div data-node="hintBlock" data-color="gray">

**Single terminal configuration**

</div>

If one terminal is intended for use set the `UseMultipleTerminals` to <mark data-color="red">False</mark>

```
            <setting name="UseMultipleTerminals" serializeAs="String">
                <value>False</value>
            </setting>
```

And proceed to the following settings:

```
            <setting name="Server" serializeAs="String">
                <value>localhost</value>
            </setting>
            <setting name="Port" serializeAs="String">
                <value>6678</value>
            </setting>
            <setting name="ApiVersion" serializeAs="String">
                <value>104</value>
            </setting>
            <setting name="Currency" serializeAs="String">
                <value>981</value>
            </setting>
            <setting name="Languare" serializeAs="String">
                <value>EN</value>
            </setting>
```

`Server`  Input the network address where the **ECRCommX service** is hosted; \
---  --- \
`Port`  Enter the communication port for the service.\
Port could be found in the configuration file located within the ECRCommX installation directory; \
`ApiVersion`  Specify the API version required by the ECRCommX service.This value is also listed in the service directory configuration file; \
`Currency`  Enter the numerical currency code to be used for all processed transactions; \
`Language`  Select the language.\
That value will be used and displayed in the ECRCommX log;

<div data-node="hintBlock" data-color="gray">

**Multiple terminal configuration**

</div>

When `UseMultipleTerminals` set to <mark data-color="green">true</mark>, settings above are ignored and plugin use following parameters instead:

```
            <setting name="ServersMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>Bankname|localhost</string>
						<string>Name of Syrve Office payment type|value</string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="PortsMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>Bankname|6678</string>
						<string>Name of Syrve Office payment type|value</string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="ApiVersionsMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>Bankname|104</string>
						<string>Name of Syrve Office payment type|value</string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="CurrenciesMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>Bankname|981</string>
						<string>Name of Syrve Office payment type|value</string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="LanguaresMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>Bankname|EN</string>
						<string>Name of Syrve Office payment type|value</string>
                    </ArrayOfString>
                </value>
            </setting>
```

The parameters for this setup are identical to the **Single Terminal Configuration**. However, each value must be mapped to its own corresponding payment method.

<div data-node="hintBlock" data-color="orangeYellow">

The system follows a specific logic, when a **Payment Type** is selected on the payment screen, the plugin performs:

1. Scanning the configuration file for the selected payment type by name.
2. It identifies the specific terminal values (Address, Port etc.) mapped to that method.
3. A connection is established with the corresponding terminal to initiate the transaction.

</div>

Regardless of the number of terminals connected, the following parameters must be defined at the bottom of the configuration file:

```
            <setting name="WaitingTimeInSeconds" serializeAs="String">
                <value>20</value>
            </setting>
            <setting name="PluginFolderName" serializeAs="String">
                <value>Resto.Front.Api.ECRXConnectGE</value>
            </setting>
            <setting name="BankName" serializeAs="String">
                <value>TBC</value>
            </setting>
            <setting name="СompanyName" serializeAs="String">
                <value>Syrve</value>
            </setting>
```

| `WaitingTimeInSeconds` | Define the maximum time (in seconds) the plugin will wait for a response from the bank terminal; |
| --- | --- |
| `PluginFolderName` | Enter the exact name of the plugin folder as it appears in the`../Front/Plugins` directory; |
| `BankName` | Enter the name of the bank as configured on the physical bank terminals; |
| `СompanyName` | Enter the name of the company.It is recommended to keep this value as **Syrve**; |

### **Features of work**

#### **Several terminal use**

If multiple terminals are defined in the configuration file, every terminal must be powered on and reachable. If even a single defined terminal is disconnected or offline, processing payments is impossible on any terminal, including those that are currently online.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡Plugin doesn't start**

</div>

Check the `.log` file. In most cases, the specific cause of the failure is documented here.

Other possible causes:

- Ensure that `.dll` files in plugin's folder are unlocked(in file **Properties**);
- Delete the plugin folder from the `%appdata%\Syrve\CashServer\PluginConfigs` directory;

<div data-node="hintBlock" data-color="gray">

**💡Payments display only at one terminal, even if several are connected**

</div>

The plugin identifies terminals based on a specific structure. The *Payment Method Name* must be matched to corresponding *Value*. Any deviation from this structure - such as syntax errors, extra spaces, or invalid characters - will cause the mapping to fail.

In the following example, the mapping fails because the credentials are not following the structure:

```
            <setting name="ServersMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>localhost|Bankname</string>
                    </ArrayOfString>
                </value>
            </setting>
```

```
            <setting name="ServersMultiple" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>localhost - Bankname</string>
                    </ArrayOfString>
                </value>
            </setting>
```

Verify accuracy of the configuration file settings, correct the values, then restart plugin.

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 1.0.32-beta+849d6681fd **[19 Jun 2026]**

</div>

- **[New feature  SOP-1117]** ECR\_GE:Upgrade the plugin to V9Preview7;
- **[New feature  SOP-1071]** ECRXConnectGE: Implementation of SilentPAY;

