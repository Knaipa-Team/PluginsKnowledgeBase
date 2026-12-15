# Resto.Front.Api.CloseSessionPlugin

`Front.API` `ES` 



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=2-description)
3. [Initial settings](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=3-initial-settings)
4. [Features of work](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=7-features-of-work)
5. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=8-common-issues-and-troubleshooting)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapiclosesessionplugin-Lo2MqJT2XuX?h=9-changelog)

### **Requirements**

To use actual version of plugin, Syrve must be at 8.7.7. or higher version.

### **Description**

This plugin is specifically designed for the Spanish region to automate the till shift closing process.

### **Initial settings**

#### **Installation**

1. Turn off the SyrvePOS before installation process;
2. Download the [plugin](https://downloads.syrve.online/plugins/Resto%20CloseSessionPlugin/);
3. Unzip the files into **..Front\\Plugins\\Resto.Front.Api.CloseSessionPlugin** directory;

#### **Plugin сonfiguration**

Locate and open the **.config** file within the **CloseSessionPlugin** directory. Modify only the variables within the `<applicationSettings>` block according to the specifications below:

```xml
      <setting name="time" serializeAs="String">
        <value>00:00:00</value>
      </setting>
      <setting name="pin" serializeAs="String">
        <value>2343</value>
      </setting>
      <setting name="interval" serializeAs="String">
        <value>00:01:00</value>
      </setting>
      <setting name="ClosePersonalSessions" serializeAs="String">
        <value>True</value>
      </setting>
      <setting name="TryCloseOnce" serializeAs="String">
        <value>False</value>
      </setting>
```

| **time** | Defines the specific time for the automatic shift closure.<br>Format: `HH:MM:SS` (e.g., `23:59:00`). |
| --- | --- |
| **pin** | The secure PIN of the registered user allowed to perform the session closure. |
| **interval** | The duration (`HH:MM:SS`) to wait before retrying a failed closure attempt.<br>❗<mark data-color="red">This parameter is ignored if **"TryCloseOnce"** is set to **True**;</mark> |
| **ClosePersonalSessions** | Set to **True** to automatically clock out all active user when the till shift closes. |
| **TryCloseOnce** | Set to **True** to restrict the plugin to a single closure attempt per day. |

- The other settings don't have to be edited;

#### **User Provisioning**

In a `pin` field of configuration file should be entered PIN of the authorized user responsible for closing the till shift;

It's highly recommended to create a dedicated independent user with the "for plugins only" option enabled. This make it easy to see if the shift was closed by the plugin or by a user.

**Example of user**

<img src="https://files.pyrus.com/services/kb?Id=b5093082-dda9-4592-8f0f-dcb1b428279b" alt="image.png" width="898" height="488">

<img src="https://files.pyrus.com/services/kb?Id=ae724f9d-f911-44b4-93db-b6c27afea5ec" alt="image.png" width="898" height="488">

| **For plugins only** | Crucial to be enabled; Setting restricts the user from being used manually at the terminal; |
| --- | --- |
| **Position** | Assign the `System Administrator` role, or any role that has full rights to close till shifts and manage personal shifts. |
| **PIN** | The user's PIN must be the same as value entered in the `pin` field of the configuration file. |

### **Features of work**

1. **Plugin does not support multiple cash register workflow**

Also the `Allow to setup fiscal receipt printing place` must be **Not specified**;

<img src="https://files.pyrus.com/services/kb?Id=d64beaf7-ffde-43d0-a011-84efae56a148" alt="image.png" width="1419" height="883">

2. **Configuration file contain the setting, that is responsible for transfering open orders to the next till shift:**

```
      <setting name="TransferOrders" serializeAs="String">
        <value>True</value>
      </setting>
```

`True` : Allows to transfer orders to the next till shift;\
`False` : Whenever the plugin attempts to close session, the message will be displayed if there's any open orders;

<img src="https://files.pyrus.com/services/kb?Id=315d88ce-8411-4047-86c7-89aabfb70551" alt="image.png" width="1920" height="1080">

If that feature intended to be used, transfering must be allowed in the **Till shift settings** within Syrve Office;

<img src="https://files.pyrus.com/services/kb?Id=818ad97b-b983-440f-9a74-99ce1145b00f" alt="image.png" width="747" height="510">

3. **When the cash registar window is opened, the till shift cannot be closed;**

Log file will display the message:

```plaintext
ERROR [ 9] - Resto.Front.Api.Exceptions.CafeSessionException: Cannot start cafe session closing because some cash operations are blocking the cash register “Virtual_test”.
```

<img src="https://files.pyrus.com/services/kb?Id=78702d46-2975-48d7-8453-59566272991d" alt="image.png" width="1920" height="1080">

4. **If everything OK, and till shift is closed, following message appears:**

<img src="https://files.pyrus.com/services/kb?Id=d157effd-7a84-44bf-a596-0729e462d15b" alt="iikoFront.Net_YmlpOrUh5m.jpg" width="1920" height="1080">

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡Time in .config file has been changed, but till shift doesn't close at scheldued time**

</div>

Information about till shift closing time stored as an `.xml` file in the following directory:

```plaintext
%appdata%\Syrve\CashServer\PluginConfigs\Resto.Front.Api.CloseSessionPlugin
```

Delete the file and restart SyrvePOS; The system will automatically generate a new file using the updated parameters from your main configuration file;

<div data-node="hintBlock" data-color="gray">

💡Cannot close session

</div>

<img src="https://files.pyrus.com/services/kb?Id=3f7dec8c-64f5-4d8e-a544-81b9e7d7e390" alt="image.png" width="1920" height="1080">

- If the automated closure fails, inspect the **.log file** for error details. Most failures occur because of missing initial setup steps.
    - Possible causes:
        - Invalid Credentials;
        - Multi cash registar conflict;
        - Missing permissions;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V8 build 1.0.18 **[12 Feb 2026]**

</div>

- **[New feature | SOP-942]** Added a configurable setting to allow orders to be transferred to the next till shift;



