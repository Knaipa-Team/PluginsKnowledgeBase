# Resto.Front.Api.BarcodeWeightReadingPlugin

`Front.API` `UA`



1. [Requirements](#requirements)
2. [Description](#description)
3. [Installation](#installation)
4. [Setting up Syrve Office Equipment](#setting-up-syrve-office-equipment)
5. [Features of work](#features-of-work)
6. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
7. [Changelog](#changelog)

### **Requirements**

To work with plugin version of Syrve need to be 8.7.7 and higher.

### **Description**

Plugin for Ukraine region, that provides functionality of adding dish to order by scanning external supplier’s barcode, with the dish weight specified.

### **Installation**

- Turn off the Syrve POS before installing plugin;
- Download the plugin in archive from this [link](https://downloads.syrve.online/plugins/Resto%20BarcodeWeightReadingPlugin/);
- Open the **../Plugins** directory, then unzip archive in created *“Resto.Front.Api.BarcodeWeightReadingPlugin”* folder;
- Configuration file shouldn’t be edited;

### **Setting up Syrve Office equipment**

Before using plugin, check that dish settings meet plugin requirement;

- Head to stock-list page;

- Create new item or edit existing;

#### **Main properties page:**

1) Dish must be included in price-list;

2) Dish shouldn’t have “Open price” for proper calculations;

![image.png](attachments/68de93e6-802a-43a4-b385-acadb3ba277c_image.png){ width="819" }

#### **Measurement units settings**

1) Basic measurement unit – **kg**;

2) Valid Barcode entered;

![image.png](attachments/fd15de82-1d66-453b-b002-b11d4e993f6a_image.png)

<div data-node="hintBlock" data-color="red">

❗The plugin is capable of reading this exact sample barcode:\
**2202043310713** or **22 020433 10713**;

1. **22** – This prefix indicates that the item is weight-based;
2. **020433** – 6-digit item number, provided by external supplier;
3. **10713** – number that stands for weight on a physical barcode, where:
    -  **1** – kilograms;
    -  **0713** – grams;

</div>

Then adjust other dish settings to it's actual parameters.

### **Features of work**

1. To scan properly: item should only have one barcode added. In case the external supplier changes, the product code also needs to be updated:
2. If guest card has exact same barcode as product code – on the order screen system prefers item to add. So guest needs to be added at “Discounts” menu: by scanning card, or manualy.

![image.png](attachments/1a218db1-6dcf-4772-ac0a-0a7a5ae10b27_image.png)

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡**Syrve POS returns informational message:

*“Entered code or track number does not belong to guest card, neither it is an item’s barcode”*

</div>

1. Check if item has universal product code;
2. Ensure that item included in price list;

![image.png](attachments/0ba2c5e4-84eb-462e-8786-1fd0dc19fbeb_image.png)

<div data-node="hintBlock" data-color="gray">

**💡**Item scanned successfully, but added without actual weight.

</div>

1. Check measurement settings;
2. Does barcode format meet requirement for plugin;
3. Is scanner added correctly to SyrvePOS;

![image.png](attachments/798cab89-338c-449a-ac65-99ae55bd4ca9_image.png)

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.12 **[16 Jul 2025]**

</div>

- **[Bugfix | SOP-666]** Resolved an issue where scanning items that is not included in price-list triggered a error;
- **[Bugfix | SOP-668]** Corrected a logic conflict triggered during the scanning guest's card. 



