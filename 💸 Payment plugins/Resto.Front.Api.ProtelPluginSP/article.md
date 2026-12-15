# Resto.Front.Api.ProtelPluginSP

`Front.API` `SP`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=4-installation)
5. [Setting up Syrve Office equipment](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=5-setting-up-syrve-office-equipment)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=6-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=7-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiprotelpluginsp-BsKqiPHQiBR?h=8-changelog)

### **Requirements**

- SyrvePOS must support Front API V8 or higher;
- Protel PMS must be configured to accept external interface connections (contact your Protel PMS administrator for connection details);

### **Description**

The Protel plugin integrates SyrvePOS with the Protel Property Management System (PMS), allowing hotel guests to charge orders directly to their room account.

The plugin registers a new external payment type in SyrvePOS. When it is used, the cashier looks up the guest by room number and posts the order as a charge on the guest's Protel folio. The plugin also allows checking a guest's balance directly from SyrvePOS.

### **Technical documentation**

Refer to the Protel PMS external interface documentation provided by your Protel PMS vendor for details on the connection protocol and server-side configuration.

### **Installation**

1. Turn off SyrvePOS before deploying the plugin;
2. Download the archive with ProtelPlugin;
3. Move files from the archive to the *"Resto.Front.Api.ProtelPlugin"* folder, that must be created in **../Front/Plugins/** directory;
4. Modify the configuration file of the plugin:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <configSections>
        <sectionGroup name="applicationSettings"
            type="System.Configuration.ApplicationSettingsGroup, System,
            Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">
            <section
                name="Resto.Front.Api.ProtelPlugin.Properties.Settings"
                type="System.Configuration.ClientSettingsSection, System,
                Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"
                requirePermission="false" />
        </sectionGroup>
    </configSections>
    <applicationSettings>
        <Resto.Front.Api.ProtelPlugin.Properties.Settings>
            <setting name="Server" serializeAs="String">
                <value>your.protel.server.address</value>
            </setting>
            <setting name="Port" serializeAs="String">
                <value>your_protel_port</value>
            </setting>
            <setting name="Outlet" serializeAs="String">
                <value>your_outlet_id</value>
            </setting>
            <setting name="User" serializeAs="String">
                <value>your_user_id</value>
            </setting>
            <setting name="EnterRoolNumberText" serializeAs="String">
                <value>Введите номер комнаты</value>
            </setting>
            <setting name="ChooseGuestText" serializeAs="String">
                <value>Выберите постояльца</value>
            </setting>
            <setting name="RoomNumberNotEntered" serializeAs="String">
                <value>Не введен номер комнаты</value>
            </setting>
            <setting name="ShowBalanceButtonText" serializeAs="String">
                <value>Protel - показать баланс</value>
            </setting>
            <setting name="PayErrorText" serializeAs="String">
                <value>Ошибка при оплате</value>
            </setting>
            <setting name="ReturnErrorText" serializeAs="String">
                <value>Ошибка при возврате</value>
            </setting>
        </Resto.Front.Api.ProtelPlugin.Properties.Settings>
    </applicationSettings>
    <startup>
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2" />
    </startup>
</configuration>
```

| **Server** | Address of the Protel PMS interface server; |
| --- | --- |
| **Port** | Port used to connect to the Protel PMS interface server; |
| **Outlet** | Outlet identifier registered on the Protel PMS side; |
| **User** | User identifier used to authenticate requests on the Protel PMS side; |
| **EnterRoolNumberText**, **ChooseGuestText**, **RoomNumberNotEntered**, **ShowBalanceButtonText**, **PayErrorText**, **ReturnErrorText** | UI text strings shown to the cashier; can be localized or reworded as needed; |

1. Launch SyrvePOS after configuration is complete;

### **Setting up Syrve Office equipment**

The Protel plugin does not create a physical equipment entity. Instead, it must be added as a non-cash payment type.

Head to **Retail Sales—>Payment types—>Add...** and configure the payment method as follows:

1. `External payment type` is selected;
2. In the drop-down menu, choose **"Protel"** as the `Non-cash type`;

<div data-node="hintBlock" data-color="red">

❗Additional payment type settings should be configured according to the property's specific needs.

</div>

### **Features of work**

<div data-node="hintBlock" data-color="greenBlue">

#### Room charge payment

</div>

- When the Protel payment type is used to pay an order, the cashier is prompted to enter a room number;
- The plugin queries Protel PMS for reservations linked to that room. If several guests are found, the cashier selects the correct guest from a list;
- On confirmation, the order is posted to the guest's folio in Protel PMS via the invoice-closing request;
- A receipt slip with the guest's name, balance, arrival/departure dates, credit limit and blocked status is printed;

<div data-node="hintBlock" data-color="greenBlue">

#### Guest balance check

</div>

- The **"Protel - показать баланс"** button in the Plugins Menu allows checking a guest's balance without processing a payment;
- The cashier enters a room number and selects a guest the same way as during payment; the guest's balance, credit limit and stay dates are printed on a slip;

<div data-node="hintBlock" data-color="gray">

**HOW TO ENABLE**

</div>

This feature is available automatically once the plugin is installed and configured; no additional setup is required.

<div data-node="hintBlock" data-color="greenBlue">

#### Refunds and order deletion

</div>

- If a payment made via Protel is refunded, the plugin sends a reversal request to Protel PMS instead of the original invoice-closing request;
- If an order that was already paid via Protel gets deleted in SyrvePOS, the plugin automatically sends the same reversal request to Protel PMS to keep the guest folio in sync;

<div data-node="hintBlock" data-color="greenBlue">

#### Tax classification caching

</div>

- The plugin maintains a local database (`ProtelPluginStorage.sdf`) that caches the mapping between SyrvePOS tax categories and Protel tax classification codes, to avoid repeated lookups;

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡 Payment fails or no response is received from Protel PMS**

</div>

Possible causes:

- The **Server** or **Port** setting does not match the Protel PMS interface address;
- Protel PMS interface service is not running or unreachable over the network;
- Firewall blocking the connection between SyrvePOS and the Protel PMS server;

**Solution:** Verify the **Server** and **Port** settings, confirm the Protel PMS interface is running, and check network/firewall connectivity between SyrvePOS and the Protel PMS server.

<div data-node="hintBlock" data-color="gray">

**💡 "There is such room" / room not found**

</div>

- The entered room number has no matching reservation in Protel PMS;

**Solution:** Verify the room number and confirm an active reservation exists for that room in Protel PMS.

<div data-node="hintBlock" data-color="gray">

**💡 Guest is not selected**

</div>

- The cashier closed the guest chooser popup without selecting a guest;

**Solution:** Re-attempt the payment and select a guest from the list before confirming.

<div data-node="hintBlock" data-color="gray">

**💡 Payment or return error ("Ошибка при оплате" / "Ошибка при возврате")**

</div>

- Protel PMS returned an unsuccessful response (`Success` code other than `0`) when closing or reopening the invoice;

**Solution:** Check the plugin log for the response returned by Protel PMS and verify the outlet/user identifiers and guest folio status on the Protel PMS side.

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.15

</div>

- Initial release of the Protel plugin for SyrvePOS.

