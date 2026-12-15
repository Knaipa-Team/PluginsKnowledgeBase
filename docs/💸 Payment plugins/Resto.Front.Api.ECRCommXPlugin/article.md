# Resto.Front.Api.ECRCommXPlugin

`Front.API` `UA`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [Installation](#installation)
5. [Setting up Syrve office equipment](#setting-up-the-syrve-office-equipment)
6. [Features of work](#features-of-work)
7. [Common issues and troubleshooting](#common-issue-and-troubleshooting)
8. [Changelog](#changelog)

### **Requirements**

- To use actual version of the integration Syrve has to be at version 9.3.6 or higher
- Bank terminal must be configured with the BPOS1 protocol;
- ECR ActiveX Library v1.9.4.6 or higher must be installed;
    - Download drivers for terminal if needed;

<div data-node="attachmentsGroup">
[ECR_ActiveX_Library_x32_v.1.9.4.6.exe](attachments/95aafa19-bbbf-45f7-8fd3-c0eac0c2a409_ECR_ActiveX_Library_x32_v.1.9.4.6.exe)
[ECR_ActiveX_Library_x32_v.1.10.5.8.exe](attachments/7f8d2c29-d1dc-44bd-8fd2-be73829fe5df_ECR_ActiveX_Library_x32_v.1.10.5.8.exe)
</div>

### **Description**

Integration for Ukrainian region to connect terminals via BPOS1 bank protocol to SyrvePOS.\
ECR supports all bank terminal models, where protocol BPOS1 can be set up.

The plugin integrates ECR payment system capabilities into Syrve Office, supporting the setup of external payment methods. Once configured, the integration empowers SyrvePOS to relay bank details directly to the fiscal printer, meeting all Ukrainian legal requirements for transaction records.

### **Technical documentation**

<div data-node="attachmentsGroup">
[Відміна_часткова.pdf](attachments/d87424e1-4ab6-479b-9e91-ffaa80e20523_%D0%92%D1%96%D0%B4%D0%BC%D1%96%D0%BD%D0%B0_%D1%87%D0%B0%D1%81%D1%82%D0%BA%D0%BE%D0%B2%D0%B0.pdf)
[Алгоритм_взаємодії.pdf](attachments/bdfd62d7-e7db-41e8-9f08-e31e1344b184_%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%B2%D0%B7%D0%B0%D1%94%D0%BC%D0%BE%D0%B4%D1%96%D1%97.pdf)
[Коди_відповіді.pdf](attachments/4c400d99-89c4-4b4f-9dcf-73bfbd38eb85_%D0%9A%D0%BE%D0%B4%D0%B8_%D0%B2%D1%96%D0%B4%D0%BF%D0%BE%D0%B2%D1%96%D0%B4%D1%96.pdf)
[МАНУАЛ_ECRCommX B-POS1_v3_2_3.pdf](attachments/8e4bf05c-f8c4-4024-baee-989a476fd32e_%D0%9C%D0%90%D0%9D%D0%A3%D0%90%D0%9B_ECRCommX%20B-POS1_v3_2_3.pdf)
</div>

Official documentation provided by **Ingenico Group** for the BPOS1 communication protocol.

### **Installation**

1. Before deploying, turn off the SyrvePOS;
2. Download the archive via the [link](https://downloads.syrve.online/plugins/Resto.Front.Api.Ecr/);
3. Deploy files in archive to *"Resto.Front.Api.ECRCommXPlugin"* folder;
4. Adjust configuration file:

```xml
	<setting name="UseIpConnection" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="Ip" serializeAs="String">
                <value>0</value>
            </setting>
            <setting name="Port" serializeAs="String">
                <value>0</value>
            </setting>
            <setting name="COM" serializeAs="String">
                <value>0</value>
            </setting>
            <setting name="UseMultiTerminalMerchantId" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="DefaultMerchant" serializeAs="String">
                <value>1</value>
            </setting>
            <setting name="PrintSlips" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="TimeOut" serializeAs="String">
                <value>00:01:20</value>
            </setting>
            <setting name="NameBank" serializeAs="String">
                <value></value>
            </setting>
```

| **UseIpConnection** | Enter **true** if bank terminal connected via TCP\\IP; |
| --- | --- |
| **Ip** | Specify IP adress of the terminal; |
| **Port** | Select the TCP port in case IP connection is used; |
| **COM** | Select the COM port in order to connect terminal via cable; |
| **UseMultiTerminalMerchantId** | If [multiple terminal used](#multi-terminal-configuration) - type <mark data-color="green">true</mark>; |
| **DefaultMerchant** | Input the primary merchant number that is assigned to the bank terminal; |
| **PrintSlips** | Print bank details on physical printer separately from fiscal receipt; |
| **TimeOut** | Maximum amount of time the SyrvePOS has to receive a response from the terminal; It's best to retain the default value to prevent errors; |
| **NameBank** | Specify the bank name that will be used in the fiscal receipt if the AcquirerId parameter is not returned by the bank terminal. This setting is used for single terminal configuration. For multi-terminal configuration, add the bank name at the end of the MerchantIds string; |

1. Lauch SyrvePOS to load "ECRCom Payment" type of non-cash payment;

#### **Plugin update**

It's highly recommended to create new payment method and remove old configuration files\\

*(Syrve—>CashServer—>PluginConfigs)* during deployment.\
Ensure the preparation steps are done before running newer version of plugin.

### **Setting up the Syrve Office equipment**

Head to **Retail Sales—>Payment types—>Add...**

Then setup payment method as following:

1. `External payment type` is selected;
2. In drop-down menu choose *"Resto.Front.Api.ECRCommXPlugin"* as a `Non-cash type`;

![image.png](attachments/1a67d982-aa75-4d74-986e-3c3ab9ab3dd1_image.png)

<div data-node="hintBlock" data-color="red">

❗Additional settings should be configured according to the restaurant's specific needs.

</div>

### **Features of work**

#### Multi-Terminal Configuration

This feature enables the plugin to interface with several terminals linked to a single SyrvePOS.\\

When the `UseMultyTerminalSettings` is enabled, standard configuration file settings are **ignored**. In this mode, the system references a `MerchantIds` string array;\
he format is:

```
POS name|MerchantId|UseEthernet|IP|Port|COM|BankName
```

Example:

```xml
<string>Kasa-ALKO|1|false|192.168.0.52|2000|7|ПриватБанк</string>
<string>Kasa-Kitchen|2|true|192.168.0.113|2000|7|А-БАНК</string>
```

#### **Automatic X and Z reports**

- While till shift is opening, an X-report operation triggers on a bank terminal;
- During the closing till shift in SyrvePOS - Z-report prints as well.

That feature could help compare financial information between bank terminal and Syrve.

#### **UI controls explanation**

The plugin adds UI controls that communicate with the bank terminal via the BPOS1 protocol to execute commands.

![image.png](attachments/89074ca5-e5c6-421c-9571-41d776de8c2d_image.png)

| **ECR Check connection** | Verifies the connectivity status between the bank terminal and SyrvePOS; |
| --- | --- |
| **ECR Print full report** | Sends command to bank terminal to print report about all of recent transactions; |
| **ECR Print receipt copy** | Generates a duplicate of the last transaction receipt; |
| **ECR Print the closure report** | Print the Z-report(shift closure report), the same as prints with the till shift closure; |
| **ECR Print summary report** | Basically a X-report, the same as prints with the till shift opening; |

#### **Interaction with fiscal plugins**

In order to use the plugin with fiscal plugins such as Checkbox or Artsoft - the latest versions \\

(V9 Preview6) is required to correctly process the bank details receiving and printing on fiscal receipt.

In case outdated fiscal plugins are used (V9 Preview4, V9 Preview2 and lower) - the errors will appear.

### **Common issue and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡No X-report while opening till shift/executing "Bank: print summary report"**

</div>

Possible causes:

- Terminal isn't connected;
- No registered sales on a bank terminal;

<div data-node="hintBlock" data-color="gray">

**💡Infinite loading while executing action(paymen, X-report, etc.)**

</div>

![image.png](attachments/c5195dcf-4707-4cb9-b9e5-b7814300ce6f_image.png)

Connection error: SyrvePOS and bank terminal had a connection break that caused problem.

Restart SyrvePOS, establish connection with terminal and pay order again.

<div data-node="hintBlock" data-color="red">

❗If payment was complete on a bank terminal - return it manually via terminal interface before paying again.

</div>

<div data-node="hintBlock" data-color="gray">

**💡Can't set the connection with terminal**

</div>

![image.png](attachments/d6175ceb-9d81-4ef5-badd-d6be9aec9532_image.png)

- Incorrect connection mode is selected in config file;
- Ensure that terminal and PC have the same subnetwork (192.168.\*\*0.\*\*123);
- Reboot PC\\Internet-router\\Bank terminal;
- If COM interface is used -  turn off and turn on the COM port in a Windows Device Manager. Then reboot SyrvePOS and check connection again;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.9  V9 build 2.0.10 **[20 Jul 2026]**

</div>

- **[New feature  SOP-1105]** Implemented the logic for passing the AcquirerId parameter. Added `NameBank` configuration parameter for single terminal configuration;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.7 **[18 May 2026]**

</div>

- **[Bugfix  SOP-1068]** Refined an issue with refund on wrong merchant;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.6 **[23 Apr 2026]**

</div>

- **[Improvement  SOP-934]** Plugin refactoring were made:
    - Unused functiont were removed;
    - The general workflow logic was enhanced;
    - Implemented new mechanism of Multi-Merchant workflow;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.56 **[11 Mar 2026]**

</div>

- **[New feature  SOP-931]** Implemented new method of getting information from the bank terminals to display in fiscal receipt instead of parsing information from the document template;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.51 **[19 Feb 2026]**

</div>

- **[New feature  SOP-895]** Removede unneccessary information from the bank details;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.51 **[04 Feb 2026]**

</div>

- **[New feature  SOP-880]** Enhaced the parsing template to output correct bank details in fiscal receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.46 **[15 Jan 2026]**

</div>

- **[Bugfix  SOP-862]** Fixed an issue in ReplaceLines; Fixed a problem with parsing data from terminal if different payment methods were used;
- **[New feature]** Integrated a new refund workflow where the RRN is entered automatically, which replaces the previous manual entry requirement;

