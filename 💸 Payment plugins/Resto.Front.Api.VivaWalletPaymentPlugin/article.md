# Resto.Front.Api.VivaWalletPaymentPlugin

1. [Requirements](https://pyrus.com/t#kb/article/C23GURn0cpY?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/C23GURn0cpY?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/C23GURn0cpY?h=3-installation)
4. [Initial settings](https://pyrus.com/t#kb/article/C23GURn0cpY?h=4-initial-settings)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/C23GURn0cpY?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/C23GURn0cpY?h=7-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/C23GURn0cpY?h=8-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/C23GURn0cpY?h=9-changelog)

### **Requirements**

To use the integration Syrve must be at version 8.7.7 and higher;

The plugin communicates with the payment terminal via VivaWallet's cloud API (VivaWallet Next protocol) — no direct local connection to the terminal and no additional terminal drivers are required.

### **Description**

The integration provides a connection between SyrvePOS and the VivaWallet payment system via the VivaWallet Next protocol. All communication with the payment terminal goes through VivaWallet's cloud API, without a direct local connection to the terminal.

### **Installation**

1. Turn off the SyrvePOS before installing;
2. Download the [plugin](https://downloads.syrve.online/plugins/Resto%20VivaWalletPayment/);
3. Unlock the archive with plugin (File properties —> "Unlock" checkbox);
4. Create folder in ..\\Front\\Plugin directory and deploy all the files here;

### **Initial settings**

#### **Configuration file**

```
<Resto.Front.Api.VivaWalletPaymentPlugin.Properties.Settings>
      <setting name="settings" serializeAs="String">
          <value></value>
      </setting>
      <setting name="terminal_id" serializeAs="String">
          <value></value>
      </setting>
      <setting name="terminal_merchant_id" serializeAs="String">
          <value></value>
      </setting>
      <setting name="auth_server" serializeAs="String">
          <value>https://accounts.vivapayments.com/</value>
      </setting>
      <setting name="print_receipt" serializeAs="String">
          <value>False</value>
      </setting>
      <setting name="currency" serializeAs="String">
          <value>826</value>
      </setting>
      <setting name="server" serializeAs="String">
          <value>https://api.vivapayments.com/</value>
      </setting>
      <setting name="timeout" serializeAs="String">
          <value>00:02:00</value>
      </setting>
      <setting name="cancel_timeout" serializeAs="String">
          <value>00:01:00</value>
      </setting>
      <setting name="debugMode" serializeAs="String">
          <value>True</value>
      </setting>
      <setting name="enableTips" serializeAs="String">
          <value>True</value>
      </setting>
      <setting name="card_types" serializeAs="Xml">
          <value>
              <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                  <string>visa</string>
                  <string>mastercard</string>
                  <string>maestro</string>
                  <string>mir</string>
              </ArrayOfString>
          </value>
      </setting>
      <setting name="onlyCashRefunds" serializeAs="String">
          <value>False</value>
      </setting>
      <setting name="ISV_clientId" serializeAs="String">
          <value />
      </setting>
      <setting name="Demo" serializeAs="String">
          <value>False</value>
      </setting>
      <setting name="DemoISV_clientId" serializeAs="String">
          <value />
      </setting>
```

| **settings** | VivaWallet Account ID |
| --- | --- |
| **terminal_id** | VivaWallet terminal ID. Can be discovered in VivaWallet dashboard |
| **terminal_merchant_id** | VivaWallet terminal merchant ID. Can be discovered in VivaWallet dashboard |
| auth\_server | The address used for user identification during transactions. Please leave this unchanged. |
| print\_receipt | This setting controls the printing of receipts from the Viva terminal |
| currency | Numeric ISO code for the transaction currency. |
| server | We use this address when conducting transactions. Please leave this unchanged. |
| timeout | The timeout period during which we are waiting for the Viva transaction to be completed |
| cancel\_timeout | This setting determines the timeout period during which we expect the transaction to be rolled back. |
| debugMode | Enable debug mode with the plugin. |
| enableTips | This setting is enabling tips for VivaWallet |
| card\_types | This setting determines the types of charts that will be displayed in custom Z reports from the terminal |
| onlyCashRefunds | This setting prohibits refunds for Viva payments by any method other than cash. |
| ISV\_clientId | Viva user ID. This can be found in the Viva dashboard. |
| Demo | This setting determines the status of the Viva account. If the Viva account is in demo mode, set it to True; otherwise, set it to False. |
| DemoISV\_clientId | If the Viva dashboard is in demo mode, enter the demo ID here, which can be found in the Viva dashboard. |

### **Setting up Syrve Office equipment**

The VivaWallet plugin does not create a physical equipment entity. Instead, it must be added as a non-cash payment type.

Head to **Retail Sales—>Payment types—>Add...** and configure the payment method as follows:

1. `External payment type` is selected;
2. In the drop-down menu, choose **"VivaWallet"** as the `Non-cash type`;

<div data-node="hintBlock" data-color="red">

❗The `terminal_id`, `terminal_merchant_id` and `ISV_clientId` values in the plugin configuration file must match the VivaWallet account this payment type is linked to.

</div>

### **Features of work**

**UI controls**

Plugin adds the new button to **PLUGINS** window: VivaWallet - Z-report.\
That fuction triggers summary report printing.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

💡**Plugin cannot load**

</div>

- Verify that the **.dll** files are unlocked;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 2.0.51 **[22 Oct 2026]**

</div>

- **[New feature  SOP-1272]** VivaWallet: Enhancement of the SilentPay method for a self-service kiosk;

<div data-node="hintBlock" data-color="gray">

build 2.0.48 **[29 Sep 2026]**

</div>

- **[New feature  SOP-1229]** Plugins: Clean up plugin configurations;

<div data-node="hintBlock" data-color="gray">

build 2.0.47 **[28 Sep 2026]**

</div>

- **[New feature  SOP-1226]** VivaWalletPaymentPlugin: Modifying the plugin to resend requests to the device ;

<div data-node="hintBlock" data-color="gray">

build 2.0.45+8ccf0dcfea **[21 Aug 2026]**

</div>

- **[Bug fix SOP-1196]** VivaWalletPayment. Fixed an error occurring during multi-currency payment;

<div data-node="hintBlock" data-color="gray">

build 2.0.44+f6ce327208 **[05 May 2026]**

</div>

- **[New feature SOP-1059]** VivaWalletPayment. Changing the payment status window;

