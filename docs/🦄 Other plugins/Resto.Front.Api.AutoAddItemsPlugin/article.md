# Resto.Front.Api.AutoAddItemsPlugin

`Front.API` `TR` `GE`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [Installation](#installation)
5. [Setting up the plugin](#setting-up-the-plugin)
6. [Features of work](#features-of-work)
7. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
8. [Changelog](#changelog)

### **Requirements**

- SyrvePOS must support Front API V8 or higher;
- A valid license for the plugin module <mark>`21125301`</mark> must be available;
- In a terminal group with several terminals, the plugin must be installed on every terminal, including the main terminal;

### **Description**

The plugin automatically adds a pre-configured set of items to a table order according to the number of guests, so that tableware, consumables, bread or chef's compliments are written off from stock correctly.

Unlike a service charge, the plugin adds real order items: each guest of the order receives the configured set once, and the stock is written off according to the item recipes.

### **Technical documentation**

The plugin works with the order opened on the SyrvePOS screen and does not require any external software or service.

All plugin data (the list of automatically added items and the list of guests that have already received them) is stored in the local plugin database on the main terminal of the terminal group.

### **Installation**

1. Turn off SyrvePOS before deploying the plugin;
2. Download the archive with AutoAddItemsPlugin;
3. Move files from the archive to the *"Resto.Front.Api.AutoAddItemsPlugin"* folder, that must be created in **../Front/Plugins/** directory;
4. Repeat steps 1–3 on every terminal of the terminal group;
5. Launch SyrvePOS and make sure the notification **"Plugin started successfully. Resto.Front.Api.AutoAddItemsPlugin"** appears;

<div data-node="hintBlock" data-color="red">

❗The plugin has no configuration file. You configure it in the plugin window in SyrvePOS; the settings are stored in the plugin database `Resto.Front.Api.AutoAddItemsPlugin.sdf` in the SyrvePOS plugin data folder of the main terminal.

</div>

### **Setting up the plugin**

Configure the list of automatically added items on the **main terminal**: open the **Plugins** menu and press **"AutoAddItemsPlugin : Automatic addition of products"**.

1. Press **"+ Add dish"**;
2. In the selection window, type part of the item name in the search field, select the item and press **Select**;
3. In the **QTY** column, enter how many units of the item are added to each guest;
4. To remove an item from the list, press the 🗑 button in its row;
5. Press **Save** to store the settings, or **Cancel** to close the window without saving;

| **Setting** | **Description** |
| --- | --- |
| **DISH NAME** | Item added to each guest. Only active dishes from the menu are available for selection; |
| **QTY** | Number of units added to each guest. Enter a whole number greater than 0; |

<div data-node="hintBlock" data-color="red">

❗The settings button is available only on the main terminal. Other terminals of the group receive the settings from the main terminal automatically, without a restart.

</div>

<div data-node="hintBlock" data-color="greenBlue">

#### Hiding zero-price items from the bill

</div>

If the added items have a zero price and must not be printed on the guest bill, disable printing for them in the item card in Syrve Office (**Additional information —> Print on bill**). Stock write-off works regardless of this setting.

### **Features of work**

<div data-node="hintBlock" data-color="greenBlue">

#### Adding items when an order is opened

</div>

When the waiter opens a table and specifies guests, the plugin adds the configured items to each guest of the order with the quantity set in the **QTY** column. Items are added only to the order opened on the screen of the terminal, on behalf of the current user.

<div data-node="hintBlock" data-color="gray">

**HOW TO ENABLE**

</div>

The feature works automatically after you save at least one item in the plugin settings.

<div data-node="hintBlock" data-color="greenBlue">

#### Adding new guests

</div>

When you add a new guest to an existing order, the plugin adds the configured items only to the new guest. Guests that already received the items keep the same quantity, including after the order has been sent to the kitchen or printed.

<div data-node="hintBlock" data-color="greenBlue">

#### Removing items or guests

</div>

- If you delete automatically added items from a guest, the plugin does not add them again for this guest;
- When you remove a guest from the order, the plugin stops tracking this guest and does not change the items already added;

<div data-node="hintBlock" data-color="greenBlue">

#### Splitting orders

</div>

When guests are moved into a new order created by splitting the original order, the plugin does not add the items to them again.

<div data-node="hintBlock" data-color="greenBlue">

#### Orders in Bill status, closed and deleted orders

</div>

- While the order is in the **Bill** status (pre-check printed), the plugin does not change it;
- When the order is closed or deleted, the plugin removes its data from the plugin database;

<div data-node="hintBlock" data-color="greenBlue">

#### Several terminals in a group

</div>

The plugin database is stored on the main terminal. Other terminals request the settings and the order data from the main terminal through inter-plugin communication, so you can continue an order on any terminal of the group.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡 Items are not added to the order**

</div>

- The item list is empty or was not saved (the window was closed with **Cancel**);
- The configured dish was deactivated or removed from the menu;
- The order was created without being opened on the terminal screen;
- The main terminal is turned off or unreachable from the other terminals;

**Solution:** Open the plugin window on the main terminal and check the item list, make sure the dishes are active, and check that the main terminal is running and reachable from the other terminals. Check the plugin log for errors.

<div data-node="hintBlock" data-color="gray">

**💡 "Plugin failed to start"**

</div>

- The license for the plugin module <mark>`21125301`</mark> is missing;
- Not all files from the archive were copied to the plugin folder;

**Solution:** Check the license for module 21125301, copy all files from the archive into **../Front/Plugins/Resto.Front.Api.AutoAddItemsPlugin/** again and restart SyrvePOS. Check the plugin log for details.

<div data-node="hintBlock" data-color="gray">

**💡 The plugin button is missing in the Plugins menu**

</div>

- The terminal is not the main terminal of the group;

**Solution:** Configure the items on the main terminal of the group.

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.11 **[08 Oct 2026]**

</div>

- **[New feature  SOP-1208]** Initial release: automatic addition of configured items to table orders according to the number of guests;

