# Resto.Front.Api.PrivatBankPlugin

`Front.API` `UA`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [Installation](#installation)
5. [Setting up Syrve Office equipment](#setting-up-the-syrve-office-equipment)
6. [Features of work](#features-of-work)
7. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
8. [Changelog](#changelog)

### **Requirements**

To use actual version of the integration Syrve must be version of 9.3.6 and higher.\
Bank terminal must have JSON protocol configured.

### **Description**

Plugin developed for Ukrainian region.\
Integration allows connect bank terminals via PrivatBank JSON protocol to Syrve POS.\
Supported models:

- Newland (N950)
- PAX (A920)

and others similar models that can be configured on JSON protocol.

Plugin adds ability to create external payment method in Syrve Office with PrivatBank payment system. Integrational payment method allows SyrvePOS send bank details to print in a fiscal cheque, accordingly to Ukrainian laws.

### **Technical documentation**

Information about setting up the device could be found on [PrivatBank official web-resource](https://privatbank.ua/handbook/sumishennya_json).\
And documentation for technicians:

<div data-node="attachmentsGroup">
[ECR протокол ПриватБанк (JSON based) from 17_01_2025.pdf](attachments/899c0670-0929-4f64-b6c0-58a5a2f6fdad_ECR%20%D0%BF%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB%20%D0%9F%D1%80%D0%B8%D0%B2%D0%B0%D1%82%D0%91%D0%B0%D0%BD%D0%BA%20%28JSON%20based%29%20from%2017_01_2025.pdf)
</div>

### **Installation**

1. Turn off the SyrvePOS before installing plugin;
2. Download the archive with [plugin](https://downloads.syrve.online/plugins/Resto%20PrivatBank/);
3. Create *"Resto.Front.Api.PrivatBankPlugin"* folder and unzip archive here;
4. Modify the configuration file of the plugin:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <configSections>
        <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
            <section name="Resto.Front.Api.PrivatBankPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
        </sectionGroup>
    </configSections>
    <applicationSettings>
        <Resto.Front.Api.PrivatBankPlugin.Properties.Settings>
            <setting name="UseIpConnection" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="Ip" serializeAs="String">
                <value>127.0.0.1</value>
            </setting>
            <setting name="Port" serializeAs="String">
                <value>2000</value>
            </setting>
            <setting name="COM" serializeAs="String">
                <value>COM2</value>
            </setting>
            <setting name="UseMerchants" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="DefaultMerchant" serializeAs="String">
                <value>1</value>
            </setting>
            <setting name="Merchants" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>|</string>
                        <string>|</string>
                    </ArrayOfString>
                </value>
            </setting>
            <setting name="PrintCheck" serializeAs="String">
                <value>True</value>
            </setting>
        </Resto.Front.Api.PrivatBankPlugin.Properties.Settings>
    </applicationSettings>
</configuration>
```

- Set `UseIpConnection` as <mark data-color="green">true</mark> if bank terminal will connect via Wi-fi\\Ethernet;
- Enter **local bank terminal IP** adress into `Ip` field;

<div data-node="hintBlock" data-color="red">

❗To work properly - Ip adress must ping from the computer:\\

![image.png](attachments/c0aec152-4fe6-4e28-976b-06ff7163837e_image.png){ width="516" }

Ensure that Internet is stable while using integration, to prevent connection errors;

</div>

- Enter TCP port in `Port` field, usually it's **2000** or **2100**;
- If COM\\USB connection are used - check COM number in **Windows Device manager** and enter in `COM` field;
- Set <mark data-color="green">true</mark> for `UseMerchants` if there's more than one merchant used;
- Specify merchant number in `DefaultMerchant` field;
- `Merchants` field is resposible for using more than merchants on a single bank terminal;

Field should be filled in that way:

```xml
<string> 
		*merchant number*|*Actual name of Point of sales in Syrve Office*
</string>
<string>
		2|CASH_TOV
</string>
```

If one merchant used - leave `Mechants` field blank.

- Set `Print cheque` to <mark data-color="green">True</mark> to print bank slips on the receipt printer. If set to <mark data-color="red">False</mark>, no slip will be printed.

Slip example (*What will be printed on the printer in addition to the bank terminal output*):

```json
Ідентифікатор Еквайра: ПРИВАТБАНК                                                                  
Вид операції: ОПЛАТА                                        
Сума: 0,50 грн.                                             
ПЛАТІЖНА СИСТЕМА:  Visa Credit                              
ЕПЗ: 384294********47                                       
AID: A0000000013020                                         
Мерчант: S1K80KZB                                           
Термінал № 00326328                                         
Код авторизації: 951112                                     
RRN: 108253422253             
```

<div data-node="hintBlock" data-color="red">

❗The output on bank terminal cannot be turned off via plugin settings;

</div>

1. Lauch SyrvePOS; Plugin must load and create *"Resto.Front.Api.PrivatBankPlugin"* type of non-cash payment;

### **Setting up the Syrve Office equipment**

Proceed to **Retail Sales>Payment types**, then add a **External payment type;**

To work propely ensure that following settings are used:

1. `Forbid manual input` is turned off;
2. In `Non-cash type` field *"Resto.Front.Api.PrivatBankPlugin"* is selected;
3. `Fiscal` is checked;

![image.png](attachments/a66e8a72-0f17-4ebb-b69e-a54adaefc09e_image.png)

Other settings are subjective and may be different depending on the restaurant's needs.

### **Features of work**

#### **Connection to SyrvePOS**

Once SyrvePOS is lauched and plugin started successfuly - trigger "Check connection" within Plugins window; After successful handshake the confirmation window will pop up:

![front_YpOeCzbEMu.png](attachments/ee26fb43-a468-4b6c-bfda-c924e8f52c66_front_YpOeCzbEMu.png)

On a bank terminal the green indicator should light up(instead of red):\\

![IMG_20251229_175823.jpg](attachments/519fc97f-3caa-4694-a075-c22406f4f384_IMG_20251229_175823.jpg){ width="200" }

#### **X and Z reports**

- When till shift is opened on SyrvePOS(and cash register) - an X-report also prints on bank terminal.
- Z-report prints when till shift is closing.

This helps prevent discrepancies between cash register and terminal funds.

Both reports can be printed manually - via **"Plugins"** button:

![image.png](attachments/d53a4263-eaaf-4be4-b698-d4173d71cf26_image.png)

#### **Refund**

- Orders can be refunded only on card, that was used for payment;

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡Connectivity failure happens during operation**

</div>

![image.png](attachments/2d228df5-0695-4915-a386-4ad44dfa5856_image.png)

- Invalid connection interface specified in the configuration file;
- Check connection between terminal and PC (IP\\COM changed, no internet etc.)

<div data-node="hintBlock" data-color="gray">

**💡Plugin loading error**

</div>

![image.png](attachments/d5e4921a-b0a6-410f-8bff-ea7f57b48707_image.png)

- Check and fill configuration file correctly;
- Verify plugin files integrity;
- Install or update SyrvePOS dependencies: C++, .Net framework, Microsoft Point of Service, SQL Compact etc. ;

<div data-node="hintBlock" data-color="gray">

**💡Error message while printing report**

</div>

![image.png](attachments/14b8f2ec-b4c6-4730-b38f-a643381bc3f3_image.png)

Possible reasons:

- Shift on SyrvePOS and\\or bank terminal is closed;
- No sales so far;
- Problems with data transfer(connection error with terminal, damaged link cable)

<div data-node="hintBlock" data-color="gray">

**💡Transaction failure encountered during order checkout: The payment completed successfully on the terminal, SyrvePOS returns error**

</div>

![image.png](attachments/69f4f6f3-e8b0-436d-9c20-18ece8c7ea29_image.png)

- Connection with the bank terminal lost - check the Ethernet\\USB cable or Wi-fi connection;
- Refund last transaction on the bank terminal, establish connection between SyrvePOS and bank terminal, then pay order again;

<div data-node="hintBlock" data-color="gray">

**💡Long loading during the operation**

</div>

![_oEl97WFNYX.png](attachments/b61b0e01-4e4c-43e6-92f9-4960fdc117bc__oEl97WFNYX.png)

If the connection is unstable, the system may freeze for over 2 minutes while it waits to timeout. On slower PCs, this could take even longer.

- To fix this quickly, unplug the internet cable or turn off the Wi-Fi, turn on and then try connecting again;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 2.0.15 **[18 Oct 2026]**

</div>

- **[New feature  SOP-1259]** PrivatBankPlugin:  Upgrade the plugin version to V9.;

<div data-node="hintBlock" data-color="gray">

build 2.0.15 **[08 Oct 2026]**

</div>

- **[New feature  SOP-1250]** PrivatBankPlugin: Replace the license module on the plugin.;

<div data-node="hintBlock" data-color="gray">

build 2.0.14 **[03 Sep 2026]**

</div>

- **[New feature  SOP-1166]** PrivatBank. Improve exceptions when config is not valid;

<div data-node="hintBlock" data-color="gray">

build 2.0.10 **[21 Aug 2026]**

</div>

- **[New feature  SOP-1153]** PrivatBankPlugin: Add a setting to the config to print an X report when opening a shift;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.0.7 **[11 Mar 2026]**

</div>

- **[Improvement  SOP-931]** pdated the logic for saving payment information to align with changes in the fiscal plugins, to avoid errors when plugins are used together;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.0.5 **[16 Feb 2026]**

</div>

- **[New feature  SOP-933]** New setting in configuration file appeared, adding the ability to disable the bank slip output;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 2.0.4 **[30 Jan 2026]**

</div>

- **[New feature  SOP-672]** The mandatory use of the console for connection has been removed. The terminal can be connected via a plugin.

