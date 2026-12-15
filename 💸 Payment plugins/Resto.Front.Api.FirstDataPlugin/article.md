# Resto.Front.Api.FirstDataPlugin

> *Also known as LatvPlugin*

`Front.API` `LV`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=2-description)
3. [Documentation](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=3-documentation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=7-features-of-work)
6. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=8-common-issues-and-troubleshooting)
7. [Changelog](https://pyrus.com/t#kb/article/restofrontapifirstdataplugin-J0c0GqIBAnu?h=9-changelog)

### **Requirements**

Due to regional restrictions in Latvia, only version V7 is compatible. This requires Syrve version 8.1.6 (the latest certified version).

The bank must set up the PC connection on the terminal using either a COM or IP connection before using plugin.

### **Description**

	Developed for Latvian region, plugin connects bank terminals(Yomani ML) to SyrvePOS via FirstData payment system. It allows to enstablish connection using COM\\IP connection and make transactions via card machine;

	It also adds FirstDataPlugin payment type into External payment type settings;

### **Documentation**

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=3bfded59-9717-42b1-a92c-6bd84d763b91">WorldlineYomaniML_owner_guide.pdf</a>
</div>

Owner’s guide for YONAMI ML\\XR, provided by Worldline;

### **Initial settings**

#### **Installation**

1. Shutdown the SyrvePOS;
2. Download the required version of the plugin;

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=60730956-087b-4518-a3a4-14eb6c44b8f4">Resto.Front.Api.FirstDataPlugin.V7.1.1.9.zip</a>
</div>

3. Create *Resto.Front.Api.FirstDataPlugin* folder in the ***..\\Front\\Plugins*** directory and transfer all the files from archive;
4. Remain configuration file at default values:

```
 <Resto.Front.Api.FirstDataPlugin.Properties.Settings>
   <setting name="LineLength" serializeAs="String">
    <value>40</value>
   </setting>
   <setting name="Language" serializeAs="String">
    <value>LV</value>
   </setting>
```

5. Launch SyrvePOS; Plugin will create instance of *“Resto.Front.Api.FirstDataPlugin.FirstDataPlugin”* on server;

#### **Setting up the Syrve Office equipment**

1. Head to Retail Sales>Payment methods.
2. Create new one with following settings:

<img src="https://files.pyrus.com/services/kb?Id=bfda7933-9f7b-460e-8e2f-966198dc3892" alt="image.png" width="1312" height="833">

<div data-node="hintBlock" data-color="red">

❗Mandatory settings

Select External payment type as **Type**; In **Non-cash type** select FirstDataPlugin, disable **forbid manual input**;

</div>

Other setting are individual;

### **Features of work**

	After successful start, two new UI controls appears within **Plugins** window:

<img src="https://files.pyrus.com/services/kb?Id=d6722749-242b-4b0f-a2f5-341e50c0eb30" alt="image.png" width="1920" height="1080">

| **End of day(Settlement)** | Finalizes active session on terminal and prints Z-report; |
| --- | --- |
| **Report of debit and credit counters printing** | Triggers printing of the current daily report. It provides a summary of debit and credit totals without closing the active session. |

	The plugin records activity by generating an `.xml` file within the `%appdata%\Syrve` directory. This file tracks the operational state and transaction counting.

```
<?xml version="1.0" encoding="utf-8"?>
<TransactionStatus xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ERCNumber>2</ERCNumber>
  <Status>P000</Status>
</TransactionStatus>
```

| **ERCNumber** | This value increments by **1** following every successful transaction |
| --- | --- |
| **Status** | Indicates the result of the most recent operation. A value of **P000** means no errors; |

### **Common issues and troubleshooting**



### **Changelog**

<div data-node="hintBlock" data-color="gray">

V7/V8/V9 Preview4 **23 Jun 2025**

</div>

- **[New feature | SOP-520]**  Light code refactoring; Updated API version to V8 and V9 Preview4;



