# Resto.Front.Api.ECRCommXPlugin

`Front.API` `UA`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=4-installation)
5. [Setting up Syrve office equipment](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=5-setting-up-the-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=10-common-issue-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=11-changelog)

### **Requirements**

- To use actual version of the integration Syrve has to be at version 9.3.6 or higher
- Bank terminal must be configured with the BPOS1 protocol;
- ECR ActiveX Library v1.9.4.6 or higher must be installed;
    - Download drivers for terminal if needed;

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=95aafa19-bbbf-45f7-8fd3-c0eac0c2a409">ECR_ActiveX_Library_x32_v.1.9.4.6.exe</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=7f8d2c29-d1dc-44bd-8fd2-be73829fe5df">ECR_ActiveX_Library_x32_v.1.10.5.8.exe</a>
</div>

### **Description**

Integration for Ukrainian region to connect terminals via BPOS1 bank protocol to SyrvePOS.\
ECR supports all bank terminal models, where protocol BPOS1 can be set up.

The plugin integrates ECR payment system capabilities into Syrve Office, supporting the setup of external payment methods. Once configured, the integration empowers SyrvePOS to relay bank details directly to the fiscal printer, meeting all Ukrainian legal requirements for transaction records.

### **Technical documentation**

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=d87424e1-4ab6-479b-9e91-ffaa80e20523">Відміна_часткова.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=bdfd62d7-e7db-41e8-9f08-e31e1344b184">Алгоритм_взаємодії.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=4c400d99-89c4-4b4f-9dcf-73bfbd38eb85">Коди_відповіді.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=8e4bf05c-f8c4-4024-baee-989a476fd32e">МАНУАЛ_ECRCommX B-POS1_v3_2_3.pdf</a>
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
| **UseMultiTerminalMerchantId** | If [multiple terminal used](https://pyrus.com/t#kb/article/restofrontapiecrcommxplugin-JHP6nhTHwJP?h=7-multi-terminal-configuration) - type <mark data-color="green">true</mark>; |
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

<img src="https://files.pyrus.com/services/kb?Id=1a67d982-aa75-4d74-986e-3c3ab9ab3dd1" alt="image.png" width="956" height="558">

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

<img src="https://files.pyrus.com/services/kb?Id=89074ca5-e5c6-421c-9571-41d776de8c2d" alt="image.png" width="1920" height="1060">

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

<img src="https://files.pyrus.com/services/kb?Id=c5195dcf-4707-4cb9-b9e5-b7814300ce6f" alt="image.png" width="1920" height="1080">

Connection error: SyrvePOS and bank terminal had a connection break that caused problem.

Restart SyrvePOS, establish connection with terminal and pay order again.

<div data-node="hintBlock" data-color="red">

❗If payment was complete on a bank terminal - return it manually via terminal interface before paying again.

</div>

<div data-node="hintBlock" data-color="gray">

**💡Can't set the connection with terminal**

</div>

<img src="https://files.pyrus.com/services/kb?Id=d6175ceb-9d81-4ef5-badd-d6be9aec9532" alt="image.png" width="1920" height="1080">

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

