# Resto.Front.Api.EmpirijaFiscalRegisterPlugin

`Front.API` `LT`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=4-installation)
5. [Setting up Syrve Office Equipment](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=8-changelog)

### **Requirements**

To use integration Syrve must be at version 9.3.6 or higher.

### **Description**

Integration is used to configure the integration of Empirija cash registar with the Syrve POS system in Lithuania.

The plugin adds the ability to create and configure cash registar in Syrve Office, connect it with Syrve POS system.

### **Technical documentation**

Make sure to be aknowledged with documentation, provided by Empirija, and set up your device according to information in document;

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=5c31c0f4-9ff4-463e-ad2a-6522e43f7a65">Empirija_iEKA_empifis_PUBLIC_ENGLISH_2509122.pdf</a>
</div>

*- Programmer‘s manual / The description of EmpiFis library*

### **Installation**

- Turn off Syrve POS before installing plugin;
- Dowload the archive with the [Resto.Front.Api.EmpirijaFiscalRegisterPlugin](https://downloads.syrve.online/plugins/Resto%20EmpirijaFiscalRegister/);
- Unzip archive into created “Resto.Front.Api.EmpirijaFiscalRegisterPlugin” folder in **../Front/Plugins/** directory.
- When deployed plugin, launch Syrve POS so plugin could create “Empirija Cash Register” entity;

Configure the path for Altera libraries; Locate the following section in the configuration file:

```
<setting name="PathToTheAlteraFolder" serializeAs="String">
    <value>C:\Altera</value>
</setting>
```

This setting is necessary for loading **EmpirijaFiscal** libraries. While the plugin includes its own internal libraries, specifying a path enables **automatic updates** directly from the source folder.

To perform **manual updates** instead, leave the value field blank. In this case, updates are completed by manually copying the library files into the `lib` folder within the plugin directory.

### **Setting up Syrve Office equipment**

1. Go to Administration>Equipment settings, then add "Empirija Cash Register" device;

Advanced settings shouldn't be modified;

*At this point do default Cash Registar configuration: Device name, Cash Register number, Tax categories accordingly to taxes on fiscal registrator;*

<div data-node="hintBlock" data-color="red">

**❗For correct payment via non-cash payment methods, the payment type registar must be specified, in agreement with your fiscal registar settings.**\\

</div>

1. Proceed to "Store settings">Points of sales, then select configurated Empirija cash registar;

### **Features of work**

- There's a toggle in advanced settings that allows to make full prepayment of self-pickup\\Delivery order;\\

<img src="https://files.pyrus.com/services/kb?Id=6fdfa6c4-3c4a-4b8b-a813-ff82b000bbda" alt="image.png" width="438" height="296">

- Surcharge above 100% than order sum cannot be applied, due to Empirija restrictions.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡When closing an order via “Bank card” payment method:**

</div>

Head back to **Equipment setting>Cash Register setting>Payment types and register** and set registers for payment methods;

<img src="https://files.pyrus.com/services/kb?Id=fd7b8447-189a-4cd0-9582-bfebe5b45493" alt="image.png" width="1920" height="1080">

<div data-node="hintBlock" data-color="gray">

**💡Order cannot be paid with full prepayment**

</div>

- In case it's a delivery or self-pickup order - go to [Features of work](https://pyrus.com/t#kb/article/restofrontapiempirijafiscalregisterplugin-SCliD0LkUtc?h=6-features-of-work) section and enable full prepayment for order;

<img src="https://files.pyrus.com/services/kb?Id=95a69d26-cb22-4b38-8fef-e22d8aa43741" alt="image.png" width="1920" height="1080">

Ordinary order cannot be closed with full prepayment;

<div data-node="hintBlock" data-color="red">

❗If order need to be fully prepaid - Self-pickup order type could be used for it;

</div>

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 1.0.156 **[22 Sep 2026]**

</div>

- **[New feature  SOP-1165]** EmpirijaFiscalRegisterPlugin: Improved calendar display width on the form;

<div data-node="hintBlock" data-color="gray">

build 1.0.154 **[28 Aug 2026]**

</div>

- **[New feature  SOP-1202]** EmpirijaFiscalRegister. Upgrade to API V9 version;

<div data-node="hintBlock" data-color="gray">

build 1.0.153+f2726f39a9 **[13 Jul 2026]**

</div>

- **[Bug fix  SOP-1122]** EmpirijaFiscalRegisterPlugin: Improve the output of information on the fiscal receipt;

<div data-node="hintBlock" data-color="gray">

build 1.0.152+e90d0cf8d6 **[12 Jun 2026]**

</div>

- **[New feature  SOP-1090]** EmpirijaFiscalRegisterPlugin. Enhance the discount system logic;

<div data-node="hintBlock" data-color="gray">

build 1.0.151+2526e5a4f4 **[06 May 2026]**

</div>

- **[New feature  SOP-1006]** EmpirijaFiscalRegister: Enhance the template printing;
- **[New feature  SOP-1058]** EmpirijaFiscalRegisterPlugin:Displaying bank card details;

<div data-node="hintBlock" data-color="gray">

build 1.0.147+4cc2d1d371 **[30 Apr 2026]**

</div>

- **[New feature  SOP-1003]** EmpirijaFiscalRegisterPlugin: Change the mechanics of transferring discounts and surcharges in orders;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.144 **[30 Mar 2026]**

</div>

- **[New feature  SOP-953]** Refined the library handling mechanism to ensure consistent performance during operations;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.141 **[24 Mar 2026]**

</div>

- **[Improvement  SOP-948]** Corrected the Tax calculations to prevent sum discrepancies between Syrve Office reports and Altera;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.139 **[13 Mar 2026]**

</div>

- **[New feature  SOP-973]** Added support for loading Altera libraries directly from the root directory, eliminating the need to manually copy and paste library files into the plugin folder whenever an update is required;
- **[New feature  SOP-944]** Implemented the QR printing on fiscal cheque;
- **[Bugfix  SOP-952]** Rectified a problem where a product return after partial refund resulted in incorrect order data being printed on the refund receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.135 **[23 Jan 2026]**

</div>

- **[Bugfix  SOP-877]** Fixed where surcharges were visually duplicated on the guest bill;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.134 **[19 Jan 2026]**

</div>

- **[Bugfix  SOP-877]** Resolved an issue where orders containing surcharges could not be closed; Enhanced surcharge support by adding new logic of handling orders with surcharge;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.130 **[22 Dec 2025]**

</div>

- **[Bugfix  SOP-836]** Corrected logic when refunding order from a closed till shift;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 1.0.128 **[17 Dec 2025]**

</div>

- **[New feature  SOP-770]** Introduced new payment mechanism for delivery\\self-pickup; Toggle "Enable delivery prepayment" added in equipment settings;



