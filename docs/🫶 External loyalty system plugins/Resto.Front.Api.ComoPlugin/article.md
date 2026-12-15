# Resto.Front.Api.ComoPlugin

`Front.Api` `On-demand`

1. [Requirements](https://pyrus.com/t#kb/article/FI2k8CjxClu?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/FI2k8CjxClu?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/FI2k8CjxClu?h=3-installation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapicomoplugin-FI2k8CjxClu?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/FI2k8CjxClu?h=4-features-of-work)
6. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=7-common-issues-and-troubleshooting)
7. [Changelog](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=8-changelog)

### Requirements

Como plugin available for API:

V8, to use which Syrve version 8.7+ required;\
V9, the plugin requires the Syrve 9.4+ to run.

The license module for the plugin must be activated;

### Description

Plugin provides integration with the [Como](https://www.comosense.com/) - an loyalty system with the high customer engagement through personalized rewards and coupons, data-driven insights used by many establishments across the world;\
Integration allows to manage guest's balance and gifts, add coupons within new SyrvePOS interface. It is also allows to pay with bonuses(Como Credits).

### Installation

1. Shut down the SyrvePOS;
2. Download the [archive with the plugin](https://downloads.syrve.online/plugins/Resto%20Como/);
3. Before uploading make sure it's unlocked:

<img src="https://files.pyrus.com/services/kb?Id=083e453e-710d-4259-90ea-3fe74d08f361" alt="image.png" width="532" height="512">

1. Unzip the files in the **../Front/Plugins** directory;

### **Initial settings**

#### **Configuration file**

**Here is**

<div data-node="hintBlock" data-color="gray">

**Connection settings**

</div>

```
            <setting name="api_key" serializeAs="String">
                <value>sdge456hhf</value>
            </setting>
```

This is secret password to communicate with Como. Without this, the plugin will not work. Get this from the Como Hub or support.

```
            <setting name="branch_id" serializeAs="String">
                <value>1</value>
            </setting>
            <setting name="pos_id" serializeAs="String">
                <value>1</value>
            </setting>
```

**branch_id** - store's unique location ID provided by Como. \
**pos_id** - A unique number for this specific cash register. Every terminal in store must have a different `pos_id`.

```
            <setting name="department_code" serializeAs="String">
                <value>1</value>
            </setting>
```

Leave the same value as for **branch_id**

```
            <setting name="server" serializeAs="String">
                <value>https://api.prod.bcomo.com/api/v4/</value>
            </setting>
```

The web enpoint, used for making requests to Como. Retain the default value.

<div data-node="hintBlock" data-color="gray">

**Customer check in configuration**

</div>

<img src="https://files.pyrus.com/services/kb?Id=be06ef73-8d2b-4077-aaf2-ea2e3abae0fe" alt="image.png" width="1920" height="1063">

```
            <setting name="showPhoneNumber" serializeAs="String">
                <value>True</value>
            </setting>
```

Allows guests to check in using their phone number. This is the most popular method.

```
            <setting name="showAppClientIdFIeld" serializeAs="String">
                <value>True</value>
            </setting>
```

Adds a field to find guests using their Como mobile app ID(4 digits).

```
            <setting name="showMemberIdField" serializeAs="String">
                <value>True</value>
            </setting>
```

Adds a field for guests with loyalty card numbers(8 digits).

```
            <setting name="showCustomIdentifierField" serializeAs="String">
                <value>True</value>
            </setting>
```

Allows for a custom identifier if your program uses one.

#### **Payment type setup**

After setting up the configuration file, launch the SyrvePOS. Open the Syrve Office, proceed to the **Retail Sales**—>Payment types;

- To enable the payment by guest's credits, set up the payment type

<img src="https://files.pyrus.com/services/kb?Id=7ed613e2-4a1e-4a08-a56d-c5882e8bba43" alt="image.png" width="918" height="517">

- Configure the payment method to use the coupons, when guest **isn't** selected

<img src="https://files.pyrus.com/services/kb?Id=f507f45d-425e-40b2-9471-bcafc2ed6ce7" alt="image.png" width="918" height="517">

- Create the following payment method, it will be used for the personal discounts or gifts

<img src="https://files.pyrus.com/services/kb?Id=741577ba-d11e-4d26-b554-d679f8aa1fba" alt="image.png" width="918" height="517">

### Features of work

#### QR-printing

These settings allowing print the QR code on fiscal cheque. This QR leads to a transaction page where guests can collect bonuses by entering their phone number.\
\
There is two methods of output the QR code:\\

1. Adding the QR code in the fiscal cheque footer;.

Related settings:

```
            <setting name="print_qr" serializeAs="String">
                <value>False</value>
            </setting>
```

Prints a QR code directly in the fiscal receipt footer.

```
            <setting name="qr_url" serializeAs="String">
                <value>https://qr.comosense.com/location/</value>
            </setting>
```

The base URL used for the QR code generated by the print\_qr setting. Keep the default value.\
\\

1. Print cheque as separate slip that comes after fiscal receipt.

```
            <setting name="printQR" serializeAs="String">
                <value>True</value>
            </setting>
```

Prints a separate QR code slip (distinct from the fiscal receipt footer). This depends on **branch_id** and **printAdditionalInformationForQR**.

<div data-node="hintBlock" data-color="red">

❗This is useful for fiscal devices that do not support footer customization.

</div>

```
            <setting name="printAdditionalInformationForQR" serializeAs="String">
                <value>True</value>
            </setting>
```

Enables additional text after the separate QR slip explaining that points can be redeemed for the order.

#### **Additional config settings**

<details>
<summary>Interface customizing</summary>

```
            <setting name="department_name" serializeAs="String">
                <value>test</value>
            </setting>
```

What the Como button is called on the SyrvePOS screen.

```
            <setting name="loyalty_name" serializeAs="String">
                <value>Como</value>
            </setting>
```

The name of your rewards program as it appears in the plugin window.

```
            <setting name="phone_pattern" serializeAs="String">
                <value>[0-9]{10,11}</value>
            </setting>
```

Controls how many digits are allowed (e.g. **[0-9]{10}** for 10 digits).

```
            <setting name="phone_description" serializeAs="String">
                <value>Phone number: 10 digits without country code</value>
            </setting>
```

The instructional text displayed in the phone number input window.

```
            <setting name="check_identification" serializeAs="String">
                <value>False</value>
            </setting>
```

If True, the POS will warn the cashier to ask for a loyalty card if no guest is selected before they reach the payment screen.

</details>

<details>
<summary>Receipt text settings</summary>

```
            <setting name="discount_name" serializeAs="String">
                <value>Redemption</value>
            </setting>
```

The default name for the discount as it will appear on the fiscal receipt.

```
            <setting name="discount_text" serializeAs="String">
                <value>Reward Redemption: </value>
            </setting>
```

Custom text that appears after the QR code in the fiscal receipt footer.

```
            <setting name="before_operation_text" serializeAs="String">
                <value>Total points before operation</value>
            </setting>
```

Text displayed before the "operation" amount (typically used to show the points balance before the transaction).

```
            <setting name="after_operation_text" serializeAs="String">
                <value>Total points after operation</value>
            </setting>
```

Text displayed after the points balance has changed (the balance after the transaction).

```
            <setting name="print_guest_name" serializeAs="String">
                <value>False</value>
            </setting>
```

If True, prints the guest's name in the fiscal receipt footer.

```
            <setting name="default_guest_text" serializeAs="String">
                <value>Guest name</value>
            </setting>
```

The label prefix for the guest's name (e.g., "Guest: ").

```
            <setting name="default_coupon_name" serializeAs="String">
                <value>Coupon name</value>
            </setting>
```

The label prefix for a coupon name if one is used in the order.

</details>

<div data-node="hintBlock" data-color="gray">

Order logic

</div>

```
            <setting name="UseOfficeDiscount" serializeAs="String">
                <value>False</value>
            </setting>
```

If True, COMO discounts/gifts are applied as native SyrvePOS discounts rather than separate payment methods.

```
            <setting name="NameOfficeDiscount" serializeAs="String">
                <value />
            </setting>
```

The specific name of the discount in Syrve Office that should be used when UseOfficeDiscount is enabled.

```
            <setting name="excluded_order_sources" serializeAs="Xml">
                <value>
                    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                        <string>123</string>
                    </ArrayOfString>
                </value>
            </setting>
```

A list of Syrve Office order sources that the COMO plugin should ignore.

```
            <setting name="round_sum" serializeAs="String">
                <value>False</value>
            </setting>
```

Automatically rounds the sum of COMO bonuses or other payment methods.

```
            <setting name="VatIncluded" serializeAs="String">
                <value>True</value>
            </setting>
```

Determines whether VAT should be included in the dish price calculations.

### Common issues and troubleshooting

### Changelog

<div data-node="hintBlock" data-color="gray">

build 1.1.158-beta **[23 Jul 2026]**

</div>

- **[New feature  SOP-1143]** COMO. Remove unnecessary settings from the config;
- **[New feature  SOP-1135]** COMO Plugin. QR ticket improvements;

<div data-node="hintBlock" data-color="gray">

build 1.1.156-beta **[03 Jul 2026]**

</div>

- **[New feature  SOP-1055]** Como: Plugin refactoring;

<div data-node="hintBlock" data-color="gray">

build 1.1.106-beta **[28 May 2026]**

</div>

- **[Bug fix  SOP-1066]** COMO. Coupon and gift interaction issue;

<div data-node="hintBlock" data-color="gray">

build 1.1.105-beta **[15 May 2026]**

</div>

- **[New feature  SOP-1053]** Como: Implement a mechanism for printing a receipt with a QR code;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.105  V9 build 1.1.104 **[13 May 2026]**

</div>

- **[Bugfix  SOP-1057]** Changed the mechanism of paying orders to prevent refund issue with the bonuses;
- **[Bugfix  SOP-1054]** Plugin is no longer saves the getMemberDetails response in DB, it is obtained authomatically during guest check in;\
Saving that information caused several issues: Guest cannot be checked in, some orders didn't display in COMO dashboard(COMO HUB) etc.

<div data-node="hintBlock" data-color="gray">

build 1.1.104-beta **[12 May 2026]**

</div>

- **[New feature  SOP-1053]** Como: Implement a mechanism for printing a receipt with a QR code;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.97  V9 build 1.1.96 **[5 May 2026]**

</div>

- **[Bugfix  SOP-1046]** Corrected the calculation of totalAmount when discount is applied;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.93  V9 build 1.1.91 **[14 Apr 2026]**

</div>

- **[Improvement  SOP-1011]** Implemented the fraud protectiuon, in case guest was unassigned from order - used gifts\\discounts disappear too;
- **[New feature  SOP-1009]** Added notification that appears when a guest is not found in the Como database after scanning a QR code;
- **[Bugfix  SOP-1010]** Gift refund error, was fixed with the SOP-1002 changes;
- **[New feature  SOP-1002]** Improved mechanism of handling gift's(benefit) behavior. It ensured stability and allows to delete gift(unless the order was not paid) and still be able to use that gift in new order;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.85 **[08 Apr 2026]**

</div>

- **[New feature  SOP-1014]** New button appeared, allowing to clean-up the database entries by COMO, to prevent the issue where plugin stops working due to CustomData entries overload; Also the automatic cleanup performs with the closure of till shift;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.81 **[24 Mar 2026]**

</div>

- **[Improvement  SOP-1012]** Changed the location where order information is stored: local DB is no longer exist, information are stored in CustomData within **entities.db** database;

<div data-node="hintBlock" data-color="gray">

V8 \\ V9Preview4 build 1.1.80 **[24 Mar 2026]**

</div>

- **[Bugfix  SOP-995]** Enhance logic of the SOP-985 to correct some related issues;

<div data-node="hintBlock" data-color="gray">

V8 \\ V9Preview4 build 1.1.76 **[13 Mar 2026]**

</div>

- **[New feature  SOP-985]** Added new parameter in the configuration file "VatIncluded" to ehance workflow with the taxes;

<div data-node="hintBlock" data-color="gray">

V8 \\ V9Preview4 build 1.1.71  V9 build 1.1.72 **[12 Mar 2026]**

</div>

- **[Improvement  SOP-990]** Small code enhancement; API version upgrade;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.70 **[10 Mar 2026]**

</div>

- **[Bugfix  SOP-975]** Deleted the odd validations that caused the ***'Object is not set as a reference'*** error when paying with bonuses;
- **[Bugfix  SOP-979]** Resolved an issue where Como discount used in order didn't displayed in the Como loyalty system;
- **[Bugfix  SOP-983]** Fixed an issue where dish price without discount was not correctly transmitted;
- **[Bugfix  SOP-974]** Improved the touchscreen keyboard to fix the issue when first ten touches are ignored;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.66 **[06 Feb 2026]**

</div>

- **[Bugfix  SOP-917]** Corrected sending information on discounts to an external system;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.65 **[04 Feb 2026]**

</div>

- **[Bugfix  SOP-918]** Fixed a problem with the plugin launch;

<div data-node="hintBlock" data-color="gray">

V8 build 1.1.56 **[22 Jan 2026]**

</div>

- **[New feature  SOP-828]** Improved correctness of sending price values in discount and surcharge;

