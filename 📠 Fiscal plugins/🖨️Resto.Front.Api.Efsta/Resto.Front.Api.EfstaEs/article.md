# Resto.Front.Api.EfstaEs

`Front.API` `ES`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=3-technical-documentation)
4. [EFR configuration](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=4-efr-configuration)
5. [Plugin installation](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=5-plugin-installation)
6. [Setting up the Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=6-setting-up-the-syrve-office-equipment)
7. [Features of work](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=7-features-of-work)
8. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=10-common-issues-and-troubleshooting)
9. [Changelog](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=11-changelog)

### **Requirements**

Plugin requires **Syrve** version 9.4 or higher.

The **efsta© EFR** must be installed and configured.

### **Description**

Developed for Spain, this plugin connects Syrve POS with EFR. It enables receipt printing in compliance with Spanish law and allows for the setup and configuration of cash registers in Syrve Office.

### **Technical documentation**

Since efsta for Spain still in development state, there's only the documentation on the public efsta docs:

> [https://docs.efsta.eu/efr/ES/](https://docs.efsta.eu/efr/ES/)

**Quick start**

> [https://docs.efsta.eu/efr/ES/fiscal](https://docs.efsta.eu/efr/ES/fiscal)

**EFR requirements**

> [https://docs.efsta.eu/efr/ES/verifactu](https://docs.efsta.eu/efr/ES/verifactu)

**VERI*FACTU description**

### **EFR configuration**

To operate correctly - EFR must be activated, and have <mark data-color="green">'online'</mark> status;

1. Head to the **Perfil** tab

Fill the **Badge** and **TaxId** fields. Here also the **Certificate number** could be selected;

<img src="https://files.pyrus.com/services/kb?Id=eca64a11-7978-4d42-94a6-004411e2593d" alt="image.png" width="1331" height="710">



2. On a **Base** tab, select the **Region**. *TaxId*, *Label*, *Nam* should be entered automatically once EFR will be activated and plugin started.

<img src="https://files.pyrus.com/services/kb?Id=4c277522-8da9-44da-a9fc-46b4cc63fce8" alt="image.png" width="1332" height="416">



3. Proceed to **Control** tab, where certificates need to be added(check how to correctly add certificated in efsta documentation):

<img src="https://files.pyrus.com/services/kb?Id=8a09e13f-d5cd-44ec-b7af-fc95f50cb3b7" alt="image.png" width="1331" height="489">

In case everything is done correctly, the <mark data-color="green">'online'</mark> status must appear, meaning the EFR service is set up for work;

<img src="https://files.pyrus.com/services/kb?Id=f09bd80e-6019-471a-ae70-7b63f6e05cc9" alt="image.png" width="1332" height="945">

### **Plugin installation**

1. Close SyrvePOS completely before starting;
2. Download the plugin archive;
3. Navigate to the `..\Front\Plugins` directory;
4. Create a folder named `Resto.Front.Api.efstaES`;
5. Extract the archive into new folder;
6. Leave the **.config** file as it is;
7. Launch SyrvePOS. The plugin will automatically create the **EFSTA [ES]** entity on the server once it loads;

### **Setting up the Syrve Office equipment**

Go to **Administration > Equipment settings** and click **Add**. Choose **Cash register, receipt printer**, then select **EFSTA [ES]** from the list of available devices.



1. In Advanced settings fill the required fields:

<img src="https://files.pyrus.com/services/kb?Id=3aaa53a7-bd41-497f-bd78-a4dfad0abfa7" alt="image.png" width="436" height="610">

| Host | Set the address to EFR service; In case EFR installed locally - value must be left at **localhost**; |
| --- | --- |
| Port | Specify the port; Default is **5618**; |
| MaxCachePaymentSum | Max sum of the non-invoice(Factura-Simplificada) payment; |
| Header Logo Path | Path to the header logo that will print on the receipt; |
| Footer Logo Path | Path to the footer logo; |

<div data-node="hintBlock" data-color="red">

❗If using a remote EFR service, verify that the firewall on the remote computer is configured to allow traffic through the required ports. This is essential for a stable connection with SyrvePOS.

</div>

Leave other fields at the default values.



	Enter the cash register number, name, and other required identification details. Set the **Payment types**, **Registers**, and **Tax categories** to match the specific Efsta EFR parameters.

<div data-node="hintBlock" data-color="red">

❗Every menu item, modifier, and product in the price list must have a defined tax rate. This is **mandatory** for Efsta EFR to process and finalize orders.

</div>



2. Within **Equipment Settings**, ensure the **Terminal Name** contains **only numeric characters**. Non-numeric characters may cause configuration failures within the EFR system.

<img src="https://files.pyrus.com/services/kb?Id=264b9cf6-70a5-436e-8675-1498b4397ed2" alt="image.png" width="370" height="107">



3. To enable Invoice payments, the following setting should be enabled; The checkbox is located in the **General Settings** tab within the **Store Settings**;

<img src="https://files.pyrus.com/services/kb?Id=2267d155-dc35-46e2-9628-25e5864ff432" alt="image.png" width="2063" height="919">

### **Features of work**

#### **Working with documents**

 Currently, plugin supports two types of documents: **Factura Simplificada**(Simplified Invoice) and **Factura**(Regular Invoice)

 **Simplified invoice** will be printed if details are not selected; But if order's sum is above\
`MaxCachePaymentSum` value - plugin will return warning message: 

<img src="https://files.pyrus.com/services/kb?Id=615561a5-fd23-4c5b-a2cc-d3720e5dea49" alt="image.png" width="1920" height="1080">

 To print standart **Invoice** the all of company information must be filled:

<img src="https://files.pyrus.com/services/kb?Id=63ece809-1945-43bc-bd93-0a518400e60e" alt="image.png" width="1920" height="1080">

| Company | Enter the legal name of the entity.<br>There is no strict formatting requirement; |
| --- | --- |
| Address | Enter the full registered address.<br>There is no strict formatting requirement; |
| Tax ID (NIF) | This must be the ID provided by the Tax Cabinet. It follows a **strict format**: `ES X00000000`; |
| Tax registration reason code | Enter the relevant registration code.<br>There is no strict formatting requirement; |

In case NIF is incorrect, the efsta will return error

<img src="https://files.pyrus.com/services/kb?Id=3ed54c2b-6782-4236-8f31-7a7db1aaba76" alt="image.png" width="1920" height="1080">

#### **Document reprint**

It is possible to get the receipt copy within **Closed orders** window. The cheque copy button will trigger the output of the same receipt that was printed when order closed;

<img src="https://files.pyrus.com/services/kb?Id=f469c551-29c2-4623-a44f-85837a456b0a" alt="image.png" width="1920" height="1080">

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

💡**Unable to connect to the remote server**

</div>

<img src="https://files.pyrus.com/services/kb?Id=2da87403-b9c9-4bb4-b429-867191e04e3b" alt="image.png" width="1920" height="1080">

1. In case if EFR installed on the computer:
    - Verify that EFR service is exist and running *(Win+R->services.msc->EFR)*;
    - Within **Equipment settings** ensure that connection information is set accordingly to the settings in the **EFR config**;
    - EFR is offline;
2. In case if EFR installed on the remote PC:
    - Check if the port open and accessible from the other computers;
    - The remote computer are turned off or lack internet connection;

<div data-node="hintBlock" data-color="gray">

💡**Payment register not specified**

</div>

<img src="https://files.pyrus.com/services/kb?Id=f941c056-000d-4659-9d30-035c9f8091ed" alt="image.png" width="1920" height="1080">

    - Return to the **Equipment settings** in Syrve Office and set the register for payment type;

<div data-node="hintBlock" data-color="gray">

💡**Tax categories are not specified**

</div>

<img src="https://files.pyrus.com/services/kb?Id=5757de49-77d2-476e-918d-67645fde588a" alt="image.png" width="1920" height="1080">

    - Within **Dish settings** in Syrve Office, set the tax rates for each dish specified in informational window;

<div data-node="hintBlock" data-color="gray">

💡**No certificate found**

</div>

<img src="https://files.pyrus.com/services/kb?Id=0ac349d7-f062-4bc3-8fcb-0ca458de1306" alt="image.png" width="1920" height="1080">

As error says, efsta could not find the certificates. Verify that:

- They're accessible within **EFR config** settings
- They're up-to-date;

If something is missing, proceed to [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiefstaes-HS3K9iZWmqS?h=3-technical-documentation) to the article **VERI*FACTU**, where certificate installation explained;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9 build 1.0.49 **[08 May 2026]**

</div>

- **[New feature | SOP-939]** Implemented partial prepayment accordingly to the market requirements;
- **[Bugfix | SOP-976]** Refined a bug with adding and canceling full prepayment of order;
- **[Improvement | SOP-977]** Upgraded API version to V9;

<div data-node="hintBlock" data-color="gray">

V9 Preview4 build 1.0.38 **[2 Mar 2026]**

</div>

- **[Bugfix | SOP-946]** New method of saving order data was implemented to prevent plugin errors when closing order with combined payment or simply large order;

<div data-node="hintBlock" data-color="gray">

V9 Preview4 build 1.0.37 **[26 Feb 2026]**

</div>

- **[New feature | SOP-946]** Added advanced Spanish localization in plugin;
- **[Improvement | SOP-938]** Changed text of errors related to incorrect tax rate mapping and translated it to Spanish;



