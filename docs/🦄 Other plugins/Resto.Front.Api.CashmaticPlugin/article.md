# Resto.Front.Api.CashmaticPlugin

<mark>`Front.API`</mark> `IT`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=4-installation)
5. [Setting up Syrve Office](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=5-setting-up-syrve-office)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=8-changelog)

### **Requirements**

- Syrve POS 8.5 or higher. Version 9.2.7 or higher is recommended for split bill payments.
- License for the Cashmatic plugin (module ID <mark>`21074201`</mark>).
- A Cashmatic cash machine (self-service cash recycler) that runs the Cashmatic REST API and is reachable from the POS terminal over the local network.
- A fiscal register plugin (for example, RTS) on the POS terminal. Cashmatic is triggered only when a receipt is sent to the fiscal register. See [Features of work](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=6-features-of-work).

### **Description**

The plugin integrates the Cashmatic cash machine with Syrve POS so that cash is accepted and dispensed automatically instead of being handled by the cashier.

When a cash payment is made, the plugin sends the amount to Cashmatic and opens a payment window on the POS. The order is closed after the guest inserts the money. The plugin also handles cash deposits, cash withdrawals and refunds, and adds control buttons to the **Plugins** menu of Syrve POS.

### **Technical documentation**

- Cashmatic REST API documentation and the Postman collection are provided by the manufacturer (in Italian).
- Emulator for testing without a physical device. Log in with user `cashmatic`, password `admin`:

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=5e8e13ee-39be-46cb-abfa-049a27f36efb">CTS_REST.zip</a>
</div>

### **Installation**

1. Close Syrve POS.
2. Download the plugin archive from [downloads.syrve.online](https://downloads.syrve.online/plugins/Resto%20Cashmatic/).
3. Create the folder <mark>`Resto.Front.Api.CashmaticPaymentPlugin.V8`</mark> in `C:\Program Files\Syrve\SyrveRMS\Front.Net\Plugins\` and copy all files from the archive into it.
4. Open the configuration file `Resto.Front.Api.CashmaticPaymentPlugin.dll.config` in that folder and set the connection parameters:

```
<Resto.Front.Api.CashmaticPaymentPlugin.Settings>
    <setting name="IpAddress" serializeAs="String">
        <value>192.168.0.25</value>
    </setting>
    <setting name="PortNumber" serializeAs="String">
        <value>50301</value>
    </setting>
    <setting name="UserName" serializeAs="String">
        <value>cashmatic</value>
    </setting>
    <setting name="Password" serializeAs="String">
        <value>admin</value>
    </setting>
    <setting name="WaitingTimeOpenChashmatic" serializeAs="String">
        <value>2</value>
    </setting>
</Resto.Front.Api.CashmaticPaymentPlugin.Settings>
```

| **Setting** | **Description** |
| --- | --- |
| IpAddress | IP address of the Cashmatic device in the local network. Default: `127.0.0.1`. |
| PortNumber | Cashmatic REST API port. Default: <mark>`50301`</mark>. |
| UserName | Cashmatic user that the plugin logs in with. |
| Password | Password of that Cashmatic user. |
| WaitingTimeOpenChashmatic | Delay in seconds before the plugin starts polling the device after the payment window opens. Default: `2`. |

❗ The plugin connects to <mark>`https://<IpAddress>:<PortNumber>/api`</mark>. Make sure the POS terminal can reach this address.

**5.** Start Syrve POS. The plugin log `plugin-Resto.Front.Api.CashmaticPaymentPlugin.V8.log` must contain `Cashmatic instance created successfully`.

💡 An administrator can also change the connection settings in Syrve POS: **Plugins** → **Cashmatic - Settings**. Saved values are written to the same `.config` file, and the plugin reconnects right away.

### **Setting up Syrve Office**

#### **Payment types**

Cashmatic processes only payment types of the **Cash** kind. Card and other non-cash payment types never trigger the device.

1. In Syrve Office, open **Payment types** and create or open a **Cash** payment type.
2. Choose whether the payment type is fiscal:
    - **Fiscal** (the **Fiscal** checkbox is selected): Cashmatic is triggered on every payment. No extra settings are needed.
    - **Non-fiscal** (the **Fiscal** checkbox is cleared, for example a "Training" or "Conto" payment): Cashmatic is triggered only if Syrve POS prints a zero fiscal receipt for non-fiscal payments. This depends on the regional license feature <mark>`ZERO_CHEQUE_FISCALIZATION`</mark>. See [Features of work](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=6-features-of-work).

#### **Fiscal register**

Configure the fiscal register (for example, RTS) on the terminal as usual. The plugin has no settings of its own in the fiscal register.

### **Features of work**

#### **How the plugin is triggered**

The plugin is a receipt task processor: it starts working at the moment Syrve POS sends a receipt to the fiscal register (`BeforeDoCheckAction`).

- The amount sent to Cashmatic is the total of all **processed cash** payments in the order. If the order has no cash payments (the amount is `0`), the device is not triggered and the receipt is printed as usual.
- Orders with prepayments are not processed by Cashmatic.
- ❗ If no receipt is sent to the fiscal register, the plugin is not called at all. This is expected behavior, not a plugin error.

#### **Cash payment**

1. The cashier selects a cash payment type and closes the order.
2. The plugin starts the payment on the device, and the **Cashmatic** payment window opens on the POS.
3. The guest inserts the money, and Cashmatic dispenses the change.
4. After a successful payment the receipt is printed and the order is closed. If part of the change could not be dispensed, the POS shows the amounts paid, dispensed and not dispensed, and prints a Cashmatic service slip.
5. If the payment is canceled on the device, the order stays open and the POS shows **Payment canceled**. If money was already inserted, the POS shows the inserted, dispensed and not dispensed amounts and prints a cancellation slip.

#### **Non-fiscal cash payments**

A non-fiscal cash payment triggers Cashmatic only when Syrve POS prints a zero fiscal receipt for it. Syrve POS does this only when the regional license feature <mark>`ZERO_CHEQUE_FISCALIZATION`</mark> is enabled for the restaurant.

#### **HOW TO CHECK**

Open `cash-server.log` on the terminal:

- The list after `LicensingService:DumpRegionalFeatures - Enabled regional features:` (written at Syrve POS startup) must contain `ZERO_CHEQUE_FISCALIZATION(12)`.
- When an order is paid with a non-fiscal type, the log must show:

```
[CashRegisterService:NeedPrintFiscalCheque] - Need print fiscal cheque: True [zero cheque enable case]
```

If the value is `False`, the receipt is not sent to the fiscal register and Cashmatic is not triggered.

#### **HOW TO ENABLE**

Request the regional feature `ZERO_CHEQUE_FISCALIZATION` for the restaurant's license (CRMID), then restart Syrve POS. For a full diagnostic example, see [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapicashmaticplugin-DRraxKRDeWz?h=7-common-issues-and-troubleshooting).

❗ The RTS setting **Stampa articolo a prezzo zero** (`PrintZeroPricePositions`) controls printing of zero-price items on a receipt. It does not enable zero receipts for non-fiscal payments.

#### **Refunds**

When a refund receipt is printed, the plugin dispenses the amount of the original order's cash payments from Cashmatic.

❗ Refunds work only for orders from closed cash register shifts.

#### **Cash deposit (Pay-in)**

During a cash deposit, the Cashmatic deposit window opens and the cashier inserts the money into the device. The deposited amount is registered in Syrve POS.

#### **Cash withdrawal (Pay-out)**

Before a withdrawal, the plugin checks how much cash is available for dispensing in the recycler.

- If there is enough cash, the amount is dispensed and the POS shows the dispensed and not dispensed amounts.
- If there is not enough cash, the POS offers to withdraw the available amount. Press **OK** to withdraw it or **Cancel** to cancel the operation.

#### **Plugins menu**

The plugin adds buttons to the **Plugins** menu of Syrve POS. The available buttons depend on the user's permissions:

| **Button** | **Description** | **Who can see it** |
| --- | --- | --- |
| Cashmatic - Check connection | Checks that the device is online. | All users |
| Cashmatic - Settings | Opens the connection settings window. | Administrators (`PS_ADM`) |
| Cashmatic - Restart | Restarts the Cashmatic device. | Administrators |
| Cashmatic - Power off | Switches the Cashmatic device off. | Administrators |
| Cashmatic - Deactivate plugin / Activate plugin | Temporarily turns the plugin off or on. While it is deactivated, payments, deposits and withdrawals are not sent to Cashmatic. | Administrators |

### **Common issues and troubleshooting**

**💡 Cashmatic is not triggered for a non-fiscal cash payment**

**Symptoms:**

- An order is paid with a non-fiscal cash payment type, for example "Conto" or "Training" (cash type with the **Fiscal** checkbox cleared). The order closes without the Cashmatic window, and only a non-fiscal slip is printed.
- Fiscal cash payments (for example "Contanti") on the same terminal trigger Cashmatic normally.
- Another restaurant with the same Syrve POS version, the same Cashmatic plugin version, the same fiscal plugin version (RTS) and an identical payment type works correctly.
- The Cashmatic plugin log `plugin-Resto.Front.Api.CashmaticPaymentPlugin.V8.log` has **no** `BeforeDoCheckAction` entry for this order. The plugin is not called at all.

**Cause:**

Cashmatic starts only when Syrve POS sends a receipt to the fiscal register. For a non-fiscal payment, Syrve POS sends a zero fiscal receipt only if the regional license feature <mark>`ZERO_CHEQUE_FISCALIZATION`</mark> is enabled for the restaurant. Without this feature, Syrve POS decides not to print a fiscal receipt, so the fiscal register and Cashmatic are skipped.

This is not a plugin error.

**How to diagnose:**

**Step 1.** In `cash-server.log` of the problem terminal, find the order closing. If the feature is missing, you see:

```
[CashRegisterService:PrintCheque] - Sending task to CR
[CashRegisterService:NeedPrintFiscalCheque] - Need print fiscal cheque: False [zero cheque enable case]
```

On a correctly configured restaurant, the same line shows `True [zero cheque enable case]`. After it come `Begin serial operation on CashRegister ...` and `BeforeDoCheckAction` in the Cashmatic log.

**Step 2.** In the same `cash-server.log`, find the list written at Syrve POS startup:

```
[LicensingService:DumpRegionalFeatures] - Enabled regional features:
ENFORCE_GDPR(5)
RESERVED_FOR_COUNTRY_MAPPING(9)
ZERO_CHEQUE_FISCALIZATION(12)    <- missing on the problem restaurant
UAE_ADDRESSING_SYSTEM(13)
...
```

If `ZERO_CHEQUE_FISCALIZATION(12)` is missing, this is the cause.

❗ **Misleading clues, which are not the cause:**

- **RTS setting "Stampa articolo a prezzo zero" (`PrintZeroPricePositions`).** It is often reported as "print zero items is enabled". It controls printing of zero-price items on a receipt and does not enable zero receipts for non-fiscal payments.
- **Updating the fiscal plugin (RTS), the Cashmatic plugin or FixedPriceMeal.** This does not help, because the decision is made by Syrve POS before any plugin is called.
- **`PaymentActionCancelledException` in the logs.** Check which order it belongs to. It is usually raised for a different order paid with a fiscal cash type, where the payment was canceled on the Cashmatic screen. It is not related to this problem.
- **Payment type settings.** For a non-fiscal cash type, **Print receipt** is off, **Print non-fiscal receipt** is on and **Open cash drawer** is on. These are identical on working and non-working restaurants and are not the cause.

**Solution:**

1. Request the regional license feature `ZERO_CHEQUE_FISCALIZATION` for the problem restaurant's CRMID, the same as on the working restaurant.
2. Restart Syrve POS on all terminals.
3. Check that `ZERO_CHEQUE_FISCALIZATION(12)` appears in the `Enabled regional features` list in `cash-server.log`.
4. Pay a test order with the non-fiscal type. The log must show `Need print fiscal cheque: True [zero cheque enable case]`, and the Cashmatic window must open.

**💡 "Cashmatic is offline. Check connection settings or if the Cashmatic is switched on and connected."**

- The device is switched off or not connected to the network.
- `IpAddress`, `PortNumber`, `UserName` or `Password` are wrong. The login request `/api/user/Login` fails in the plugin log.

**Solution:** Check that the device is on and reachable from the terminal. Correct the settings in **Plugins** → **Cashmatic - Settings**, then press **Cashmatic - Check connection**.

**💡 "Payment canceled" during a cash payment**

The payment was canceled on the Cashmatic screen, or the device returned a cancellation. The plugin log shows `CancelPayment` and `PaymentActionCancelledException`.

**Solution:** This is expected behavior. The order stays open, so pay it again. If money was inserted before the cancellation, check the cancellation slip for the not dispensed amount.

**💡 "Entered amount exceeds amount in cash drawer"**

There is not enough cash in the recycler to dispense the requested withdrawal.

**Solution:** Accept the offered available amount, or refill the device and repeat the withdrawal.

**💡 The order is closed without Cashmatic during a split bill payment**

The plugin log shows `Sum is 0` in `BeforeDoCheckAction`. This happens on old Syrve POS versions.

**Solution:** Update Syrve POS to 9.2.7 or higher and the plugin to 2.1.11 or higher.

### Changelog

<div data-node="hintBlock" data-color="gray">

build 2.1.11+cba4222cf2 **[11 Nov 2025]**

</div>

- **[Bug fix  SOP-635]** Cashmatic was not triggered when an order was paid with split bill (by amount or by items);

<div data-node="hintBlock" data-color="gray">

build 2.1.7+3fb6648501 **[02 Nov 2025]**

</div>

- **[New feature  SOP-349]** Plugin rebuilt with new licenses;
- **[Improvement  SOP-62]** Changed the withdrawal logic: the plugin checks the available cash and offers to withdraw the available amount;
- **[Bug fix  SOP-42]** Fixed cash deposits;
- **[Bug fix  SOP-40]** Fixed refunds through Cashmatic;
- **[Improvement  SOP-32]** Added support for non-fiscal cash payment types;
- **[New feature  SOP-31]** Added Cashmatic control buttons to the **Plugins** menu of Syrve POS;

