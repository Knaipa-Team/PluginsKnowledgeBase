# Resto.Front.Api.ChoiceQR

`Front.API` `UA`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=3-techical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=4-Installation)
5. [Essential initial settings](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=5-essential-initial-settings)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapichoiceqr-I4bEmMjfLSu?h=8-changelog)

### **Requirements**

- **Syrve must be updated to version 8.7.7** or higher before proceeding with the installation;
- Store must be registered in **LegacyAPI**;
- The connection between **SyrvePOS and CloudAPI must be established**;

### **Description**

Dedicated for Ukraine region, this plugin connects SyrvePOS with Choice. It handles all delivery orders and supports QR payments for table service.

### **Techinal documentation**

Official [API documentation](https://open-api.choiceqr.com/docs#/) provided by Choice;

### **Installation**

- Before plugin installation, shutdown the SyrvePOS;
- Download [ChoiceQR](https://downloads.syrve.online/plugins/Resto%20ChoiceQR/) plugin;
- Unzip it in *"Resto.Front.Api.ChoiceQR"* folder, that must be created in **../Front/Plugins** directory;

### **Initial settings**

#### **Modifying configuration file**

	Open the **.config** file and fill the required fields:

```xml
            <setting name="WebSocketAddress" serializeAs="String">
                <value>wss://integration-point.choiceqr.com</value>
            </setting>
            <setting name="AuthHeaderName" serializeAs="String">
                <value>x-auth</value>
            </setting>
            <setting name="AuthHeaderValue" serializeAs="String">
                <value>vjmzb-gkujn-cyugv-zybcq</value>
            </setting>
            <setting name="DualFiscalSupport" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="FlexibleDiscountId" serializeAs="String">
                <value>00000000-0000-0000-0000-000000000000</value>
            </setting>
            <setting name="FlexibleSurchargeId" serializeAs="String">
                <value>00000000-0000-0000-0000-000000000000</value>
            </setting>
            <setting name="DefaultRestoStreet" serializeAs="String">
                <value>----------</value>
            </setting>
            <setting name="DiscountIdForExternalDeliveryOrder" serializeAs="String">
                <value>00000000-0000-0000-0000-000000000000</value>
            </setting>
            <setting name="UserPIN" serializeAs="String">
                <value>1111</value>
            </setting>
            <setting name="MinQuantityBeforeSoldOut" serializeAs="String">
                <value>1</value>
            </setting>
```

| `WebSocketAddress` | Specify the full URL for the WebSocket connection; |
| --- | --- |
| `AuthHeaderName` | Define the specific authorization header name required for WebSocket access; |
| `AuthHeaderValue` | Input the unique authorization token associated with the header name. |
| `DualFiscalSupport` | Enable if establishment uses two fiscal cash registars; |
| `FlexibleDiscountID` | Retain the default value unless a specific ID is provided by your system integrator. |
| `FlexibleSurchargeId` | Retain the default value unless a specific ID is provided by your system integrator. |
| `DefaultRestoStreet` | Retain the default value unless a specific value is provided by your system integrator. |
| `DiscountIdForExternalDeliveryOrder` | Retain the default value unless a specific ID is provided by your system integrator |
| `UserPIN` | Input the valid SyrvePOS PIN code. This PIN must be assigned in empoyee card settings. |
| `MinQuantityBeforeSoldOut` | Set the value for stock monitoring. |

#### **Employee's card parameters**

In Syrve Office head to **Employees>List of Employees**; Provision a new user using the following criteria:

<img src="https://files.pyrus.com/services/kb?Id=0544a7e4-bacc-40b8-9b27-05bbd7eefbbb" alt="image.png" width="896" height="460">

| `Username` | This field is mandatory and has to be filled; |
| --- | --- |
| `Employee ID/Code` | Assign a unique ID (ensure no duplicates across the entire chain(HQ)); |
| `Position` | Select **System Administrator**;<br data-node="hardBreak">If a different role dedicated, grant it with full administrative access to SyrvePOS and permition to view storages in Syrve Office; |
| `For plug-ins only` | Must be enabled; |

<img src="https://files.pyrus.com/services/kb?Id=87d6419d-6542-4e13-a4f6-c3cb6c64bff5" alt="image.png" width="797" height="437">

- Assign a unique SyrvePOS **PIN** to the user;

#### **Payment method setup**

To enable payment processing via the Choice platform, configure payment method with the following attributes:

- Enable the **Accept External** flag;
- Paying: Set to **Both external and on restaurant side**;
- Code: Enter unique identifier up to 5 letters;

<img src="https://files.pyrus.com/services/kb?Id=10f47424-18f5-407b-82be-15176086bc9a" alt="image.png" width="954" height="557">

###  **Features of work**

#### **Show info for setting in log**

<img src="https://files.pyrus.com/services/kb?Id=c6b059f0-4c63-441d-9add-b5895e7b07a9" alt="image.png" width="1920" height="1080">

This button triggers an informational entry in plugin's log, capturing:

- Section tables IDs;
- Flexible discounts\\surcharges IDs;
- Product IDs for open-price Items;

Sample output:

```
[2026-01-07 11:37:55,371]  INFO [15] - 
---------------------
Tables info:
Section name: Kitchen
Section name: Room
	Table number: 15; Table Id: 263e9df0-e784-03f8-019a-1169a11e0079
	Table number: 29; Table Id: 263e9df0-e784-03f8-019a-1169a11e0087
	Table number: 27; Table Id: 263e9df0-e784-03f8-019a-1169a11e0085
	Table number: 23; Table Id: 263e9df0-e784-03f8-019a-1169a11e0081
	Table number: 17; Table Id: 263e9df0-e784-03f8-019a-1169a11e007b
	Table number: 19; Table Id: 263e9df0-e784-03f8-019a-1169a11e007d
	Table number: 24; Table Id: 263e9df0-e784-03f8-019a-1169a11e0082
	Table number: 14; Table Id: 263e9df0-e784-03f8-019a-1169a11e0078
	Table number: 25; Table Id: 263e9df0-e784-03f8-019a-1169a11e0083
	Table number: 20; Table Id: 263e9df0-e784-03f8-019a-1169a11e007e
	Table number: 13; Table Id: 263e9df0-e784-03f8-019a-1169a11e0077
	Table number: 16; Table Id: 263e9df0-e784-03f8-019a-1169a11e007a
	Table number: 22; Table Id: 263e9df0-e784-03f8-019a-1169a11e0080
	Table number: 30; Table Id: 263e9df0-e784-03f8-019a-1169a11e0088
	Table number: 26; Table Id: 263e9df0-e784-03f8-019a-1169a11e0084
	Table number: 11; Table Id: 263e9df0-e784-03f8-019a-1169a11e0075
	Table number: 18; Table Id: 263e9df0-e784-03f8-019a-1169a11e007c
	Table number: 21; Table Id: 263e9df0-e784-03f8-019a-1169a11e007f
	Table number: 28; Table Id: 263e9df0-e784-03f8-019a-1169a11e0086
	Table number: 12; Table Id: 263e9df0-e784-03f8-019a-1169a11e0076
Section name: Bar
	Table number: 1; Table Id: 263e9df0-e784-03f8-019a-1169a11e006b
	Table number: 5; Table Id: 263e9df0-e784-03f8-019a-1169a11e006f
	Table number: 6; Table Id: 263e9df0-e784-03f8-019a-1169a11e0070
	Table number: 2; Table Id: 263e9df0-e784-03f8-019a-1169a11e006c
	Table number: 7; Table Id: 263e9df0-e784-03f8-019a-1169a11e0071
	Table number: 3; Table Id: 263e9df0-e784-03f8-019a-1169a11e006d
	Table number: 8; Table Id: 263e9df0-e784-03f8-019a-1169a11e0072
	Table number: 10; Table Id: 263e9df0-e784-03f8-019a-1169a11e0074
	Table number: 9; Table Id: 263e9df0-e784-03f8-019a-1169a11e0073
	Table number: 4; Table Id: 263e9df0-e784-03f8-019a-1169a11e006e
---------------------

[2026-01-07 11:37:55,403]  INFO [15] - 
Flexible discounts:
Discount name: Discount. Id: 3e034a67-3e7f-4fb2-8e37-566e73ed2152
Discount name: Discount_test. Id: 37104270-7df9-4dfd-be70-cd6ec416e84c

[2026-01-07 11:37:55,405]  INFO [15] - (File: RestoHelper.cs, line 62), Function:: GetOpenPriceProductsInfo :: Start:: : 
[2026-01-07 11:37:55,467]  INFO [15] - (File: RestoHelper.cs, line 74), Function:: GetOpenPriceProductsInfo :: Finish:: : 
[2026-01-07 11:37:55,468]  INFO [15] - 
---------------------
Dishes with free price:
Product name: tips. Id: 0bea6a9b-8d12-431c-9c5e-f82fb5dc2883
Product name: delivery. Id: 83e66f43-b866-4dc3-9a8f-d00a937b9bf0
---------------------
```

#### **Payment at the table(via QR)**

Once the Table ID is mapped to the Table QR Code in the **Choice Admin Panel** and all previous setting are complete, the system operates orders as follows:

1. Waiter creates the order within SyrvePOS;
2. Waiter prints service cheque, guest's bill;
3. Order could be paid via the on-table QR code by guest;
    - Order splitting, payment processing, and final closure are performed automatically;

#### **Menu Synchronization**

Enabling the menu for the plugin requires a two-step process:

1. Export menu in **Syrve Office: Data Exchange>Legacy API>Export menu**;
    - Exported menu can be retrieved and verified via a [POST API request](https://api-eu.syrve.live/docs#tag/Menu/paths/~1api~11~1nomenclature/post);
2. Perform a manual synchronization within the **Choice Admin Panel** to pull the updated data;

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

💡Plugin is active, but no bills are appearing for the selected table

</div>

Possible reasons:

- Connectivity error: No internet connection, no connection to CloudAPI;
- TableID has been changed;
- Plugin's user profile has been deleted;
- Wrong credentails specified in **.config** file;

<div data-node="hintBlock" data-color="gray">

💡API request returns a Success Code <mark data-color="green">[200]</mark>, but the delivery is missing from SyrvePOS

</div>

- Ensure availability of the SyrvePOS in Web Office:

<img src="https://files.pyrus.com/services/kb?Id=9351b0f8-dceb-419b-99dd-c2e289119015" alt="image.png" width="846" height="310">

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.21 **[10 Mar 2026]**

</div>

- **[New feature | SOP-966]** Implemented use of FrontAPI instead of ServerAPI; It helped improve plugin's overall performance;

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.19 **[04 Mar 2026]**

</div>

- **[Bugfix | SOP-945]** Resolved an issue when closing an large order via the website, error occur on the SyrvePOS side;

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.18 **[09 Jan 2026]**

</div>

- **[New feature | SOP-851]** Enhanced logic for partial payments via QR-code;



