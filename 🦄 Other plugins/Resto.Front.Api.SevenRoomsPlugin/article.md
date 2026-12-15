# Resto.Front.Api.SevenRoomsPlugin

### `Front.API` `MENA`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=2-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=3-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=4-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=5-installation)
5. [Configuration](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=6-configuration)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=12-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=16-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapisevenroomsplugin-VIZp4cHbWN8?h=17-changelog)

---

## **Requirements**

- Syrve POS 9.5 and higher
- .NET Framework 4.7.2 or later
- Active internet connection
- SevenRooms account with API access

---

## **Description**

This plugin connects SevenRooms (reservation system) with Syrve POS. When guests arrive at your restaurant, the plugin automatically syncs this information and can either automatically open orders (Mode 2) or wait for you to open them manually (Mode 3).

It's kind of a bridge between Sevenrooms reservation manager and SyrvePOS — when someone books a table in SevenRooms and then arrives, the plugin updates Syrve POS automatically.

---

## **Technical documentation**

- **SevenRooms API documentation (Invite only):** <u>https://api-docs.sevenrooms.com/</u>

---

## **Installation**

1. Close Syrve POS completely
2. Copy plugin files to: `[Syrve Installation Path]\Plugins\`
3. Open Syrve POS — the plugin loads automatically
4. Check the log file to confirm it loaded successfully

---

## **Configuration**

All settings are in the file: `Resto.Front.Api.SevenRoomsPlugin.dll.config`

### **Step 1: Choose Your Mode**

| **Setting** | **What to enter** | **Description** |
| --- | --- | --- |
| **AutoTableOpenMode** | `True` or `False` | `True` = Plugin opens orders automatically when guests arrive<br data-node="hardBreak">`False` = You open orders manually, plugin links them automatically |

### **Step 2: Connect to SevenRooms**

| **Setting** | **What to enter** |
| --- | --- |
| **ServerAddress** | Your SevenRooms URL received from settings |
| **ClientId** | Get from SevenRooms account settings |
| **ClientSecret** | Get from SevenRooms account settings |
| **VenueGroupId** | Get from SevenRooms account settings |
| **VenueId** | Get from SevenRooms account settings |
| **PosId** | `iiko` |

### **Step 3: Syrve side settings**

| **Setting** | **What to enter** | **Why** |
| --- | --- | --- |
| **SyrveUserPin** | Employee PIN (e.g., `1111`) | Needed only if Mode is `True` (auto table open) |
| **PaymentType** | Payment type name in Syrve (e.g., `Prepayment`) | For prepayments from SevenRooms |
| **DefaultTableNumber** | `1` | Choose which table should plugin use if reservation has multiple tables |

### **Advanced Settings** 

(Optional — don't change unless you know what you're doing)

| **Setting** | **Default** | **Description** |
| --- | --- | --- |
| **PollingIntervalSec** | `90` | How often to check SevenRooms for updates (seconds) |
| **BasketDebounceMs** | `2000` | Wait time before sending order updates to SevenRooms |
| **PhoneNumberDefault** | Empty | Default phone number if guest phone is missing |
| **ManagerPins** | Empty | Manager PINs allowed to link/unlink (empty = all allowed) |
| **ManualLockHours** | `8` | How long manual links stay locked |
| **ChangeReserveStatus** | `False` | Allow plugin to change SevenRooms status |
| **MakeLeft** | `True` | Mark guest as "left" in SevenRooms when done |
| **SendUnlinkedBaskets** | `False` | Send walk-in orders to SevenRooms |
| **ExtendedLogs** | `False` | Detailed logging for troubleshooting |
| **OutboxMaxRetries** | `5` | Retry failed updates this many times |
| **OutboxBaseDelaySec** | `5` | Wait time between retries |
| **MaskGuestName** | `True` / `False` | Hide or show full names |
| **MaskGuestPhone** | `True` / `False` | Hide or show phone numbers |
| **MaskGuestEmail** | `True` / `False` | Hide or show email |

### **Guest Reservation Settings (also optional)**

| **Setting** | **Default** | **What it means** |
| --- | --- | --- |
| **ReservationArrivedStatuses** | `ARRIVED,ARRIVED_PARTIAL` | When to trigger actions (when guest arrives) |
| **SilentMatchTtlMinutes** | `120` | Max 120 minutes to wait for manual table open (Mode 3) |

---

## **Features of work**

<div data-node="hintBlock" data-color="blue">

### **Auto Table Open (Mode 2)**

</div>

When set to `AutoTableOpenMode = True`:

- Guest books in SevenRooms → Guest arrives → Plugin automatically creates an order on their table
- Guest payment (prepayment) is added automatically
- Guest information appears in Syrve
- Everything syncs automatically between systems

<img src="https://files.pyrus.com/services/kb?Id=5a5527c8-b77d-4288-8331-9a7f74d21582" alt="image.png" width="1920" height="1080">

<img src="https://files.pyrus.com/services/kb?Id=8870e51b-6bdd-4036-b453-3d39d64a8a66" alt="image.png" width="1920" height="1080">

**To use this mode:**

Set `AutoTableOpenMode = True` and make sure `SyrveUserPin` is a valid employee PIN with permission to open tables.

<div data-node="hintBlock" data-color="blue">

### **Silent (Mode 3)**

</div>

When set to `AutoTableOpenMode = False`:

- Guest books in SevenRooms → Guest arrives → Plugin waits
- You manually open the table in Syrve → Plugin automatically links it to the reservation
- Guest payment (prepayment) is added automatically
- Guest information appears in Syrve

**To use this mode:**

Set `AutoTableOpenMode = False` and open tables within 120 minutes of guest arrival. It will be linked also automatically.

<div data-node="hintBlock" data-color="blue">

### **Other features**

</div>

1. **Prepayment**
    - If guest paid in advance on SevenRooms, that payment automatically appears in Syrve
    - The amount is deducted from their final bill
    - Payment shows as the type you specified in `PaymentType` setting
2. **Tips**
    - When staff adds tips in Syrve, the plugin sends that info to SevenRooms
    - Both systems stay in sync about money
3. **Manual Control**\
Even in automatic modes, staff can:
    - **Link manually** — Connect opened in Syrve order to a reservation in Sevenrooms:

<img src="https://files.pyrus.com/services/kb?Id=2f0a7754-b675-4a98-8606-fb0276912d43" alt="image.png" width="1895" height="1063">



    - **Unlink** — Remove the connection
    - **Relink** — Change which reservation an order is linked to

---

## **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡 Plugin doesn't start**

</div>

**Causes:**

- Missing or wrong SevenRooms credentials
- Configuration file is missing or broken

**What could be done:**

1. Check all required settings have values: ServerAddress, ClientId, ClientSecret, VenueGroupId, VenueId
2. Check Syrve log file for error messages
3. Verify SevenRooms credentials haven't expired
4. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Reservations don't appear in Syrve**

</div>

**Causes:**

- Wrong SevenRooms credentials or they expired
- Wrong Venue ID or Venue Group ID
- No internet connection
- Guest hasn't arrived yet in SevenRooms

**What could be done:**

1. Verify `VenueGroupId` and `VenueId` match your SevenRooms account
2. Check internet connection
3. Check Syrve logs for error messages
4. Try refreshing or restarting the plugin

---

<div data-node="hintBlock" data-color="gray">

**💡 Orders don't link automatically**

</div>

**Causes (Mode 2 - Auto Table Open):**

- `SyrveUserPin` is wrong or doesn't have permission
- Table number doesn't exist in Syrve
- Mode is set to `False` instead of `True`

**Causes (Mode 3 - Silent):**

- You didn't manually open the table within 120 minutes
- Table number doesn't match
- Mode is set to `True` instead of `False`

**What could be done:**

1. Check what mode you're using: `AutoTableOpenMode = True` or `False`
2. For Mode 2: Verify `SyrveUserPin` is valid and has permission to open tables
3. For Mode 3: Manually open the table within 120 minutes of guest arrival
4. Make sure table number in SevenRooms matches Syrve
5. Restart Syrve POS and check logs

---

<div data-node="hintBlock" data-color="gray">

**💡 Prepayment doesn't appear in orders**

</div>

**Causes:**

- SevenRooms reservation doesn't have prepayment
- `PaymentType` name doesn't match exactly what's in Syrve
- Payment type was deleted in Syrve

**What could be done:**

1. Check SevenRooms reservation has prepayment amount
2. In Syrve Office, find **Payment Types** and verify the name matches your `PaymentType` setting exactly (case-sensitive)
3. If payment type is missing, create it with the same name as in config
4. Restart plugin and try again

---

<div data-node="hintBlock" data-color="gray">

**💡 Guest names/phone numbers are showing when they should be hidden**

</div>

**Causes:**

- Privacy masking settings are different from what you want

**What could be done:**

1. Open config file
2. Set masking to what you want:
    - `MaskGuestName = False` to show full names (or `True` to hide)
    - `MaskGuestPhone = False` to show phone (or `True` to hide)
3. Save and restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Mode change (between Auto and Silent) doesn't work**

</div>

**Causes:**

- Syrve POS wasn't restarted
- Typo in setting name or value

**What could be done:**

1. Make sure setting is exactly: `<setting name="AutoTableOpenMode"`
2. Value must be exactly `True` or `False` (capital T or F)
3. **Completely close Syrve POS** (check Task Manager)
4. Wait 5 seconds
5. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Updates to SevenRooms are failing**

</div>

**Causes:**

- Internet connection down
- SevenRooms API is down
- Credentials are wrong or expired

**What could be done:**

1. Check internet connection
2. Check if SevenRooms website is accessible
3. Verify your credentials are still valid
4. Wait a few minutes (plugin retries automatically)
5. If still failing, enable `ExtendedLogs = True` and check Syrve logs for details

---

<div data-node="hintBlock" data-color="gray">

**💡 Log files are too big**

</div>

**Causes:**

- `ExtendedLogs = True` (which is for troubleshooting)

**What could be done:**

1. Set `ExtendedLogs = False` in config
2. Restart Syrve POS
3. Delete old log files from Syrve Logs folder
4. Only use `ExtendedLogs = True` when troubleshooting

---

## **Changelog**

V9 build 1.0.57 **[11 Aug 2026]**

- **[SOP-1033]** Initial release of plugin;



