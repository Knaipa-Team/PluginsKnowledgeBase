# Resto.Front.Api.AutoClosingPlugin

`Front.Api` `On-demand` 



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=3-installation)
4. [Configuration](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=3-configuration)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=4-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapiautoclosingplugin-IWvu3QlddDQ?h=6-changelog)

### **Requirements**

Syrve version must be at 8.7.7 and higher to use that plugin.

### **Description**

The plugin provides functionality for the automated closure of delivery and self-pickup orders. Flexible configuration system allows for the customization of the closing algorithm.

### **Installation**

1. Shut down the SyrvePOS;
2. Download the [archive](https://downloads.syrve.online/plugins/Resto%20AutoClosing/) with the plugin;
3. Make sure to unblock the file(File Properties > "Unblock" checkbox) before deploying it;
4. Unzip the archive in ..\\Front\\Plugins directory;

### **Configuration**

**Delivery orders**

The configuration defines three distinct rules for managing the automated closure of delivery orders:

| **DeliverySessionCloseRule** | Closure of delivery orders happens with the end of the cafe session. |
| --- | --- |
| **DeliveryTimeCloseRule** | Closes orders automatically after a specified duration has elapsed; |
| **DeliveryStatusCloseRule** | Forces the immediate closure of an order once it reaches a defined status. |

```xml
  <DeliverySessionCloseRule>
    <IsActive>true</IsActive>
    <IsClosingOnWayStatus>true</IsClosingOnWayStatus>
    <IsClosingDeliveredStatus>true</IsClosingDeliveredStatus>
  </DeliverySessionCloseRule>
  
  <DeliveryTimeCloseRule>
    <IsActive>false</IsActive>
    <IsClosingOnWayStatus>true</IsClosingOnWayStatus>
    <IsClosingDeliveredStatus>true</IsClosingDeliveredStatus>
    <Time>00:15:00</Time>
  </DeliveryTimeCloseRule>
  
  <DeliveryStatusCloseRule>
    <IsActive>false</IsActive>
    <IsClosingOnWayStatus>true</IsClosingOnWayStatus>
    <IsClosingDeliveredStatus>true</IsClosingDeliveredStatus>
  </DeliveryStatusCloseRule>
```

| **IsActive** | Enables or disables the specific closure rule; |
| --- | --- |
| **IsClosingOnWayStatus** | Determines if the rule applies to orders in the **"On Way"** status |
| **IsClosingDeliveredStatus** | Determines if the rule applies to orders marked as **"Delivered"** |
| **Time** | Defines the precise delay before the closure in **HH:MM:SS** format.<br data-node="hardBreak">*(Only for the TimeClosureRule)* |

**Self-pickup orders**

The configuration for self-pickup orders mirrors the delivery structure, providing three rules for automated closure:

| **SelfDeliverySessionCloseRule** | Closure of self-pickup orders happens with the end of the cafe session. |
| --- | --- |
| **SelfDeliveryTimeCloseRule** | Closes orders automatically after a specified duration has elapsed; |
| **SelfDeliveryStatusCloseRule** | Forces the immediate closure of an order once it reaches a defined status. |

```
  <SelfDeliverySessionCloseRule>
    <IsActive>false</IsActive>
    <IsClosingCookingStatus>true</IsClosingCookingStatus>
    <IsClosingCookedStatus>true</IsClosingCookedStatus>
  </SelfDeliverySessionCloseRule>
  
  <SelfDeliveryTimeCloseRule>
    <IsActive>true</IsActive>
    <IsClosingCookingStatus>true</IsClosingCookingStatus>
    <IsClosingCookedStatus>true</IsClosingCookedStatus>
    <Time>00:00:01</Time>
  </SelfDeliveryTimeCloseRule>
  
  <SelfDeliveryStatusCloseRule>
    <IsActive>false</IsActive>
    <IsClosingCookingStatus>true</IsClosingCookingStatus>
    <IsClosingCookedStatus>true</IsClosingCookedStatus>
  </SelfDeliveryStatusCloseRule>
```

| **IsActive** | Enables or disables the specific closure rule; |
| --- | --- |
| **IsClosingCookingStatus** | Determines if the rule applies to orders in the "**Cooking**" status. |
| **IsClosingCookedStatus** | Determines if the rule applies to orders marked as "**Cooked**". |
| **Time** | Defines the precise delay before the closure in **HH:MM:SS** format.<br data-node="hardBreak">*(Only for the TimeClosureRule)* |

### **Features of work**

#### **General workflow**



Plugin is capable to close deliveries in:

- **"On way"** status;
- **"Delivered"** status

And self-pickup:

- **"Cooking"** status;
- **"Cooked(Ready)"** status;

So plugin cannot pay orders, only close orders to reduce the amount of actions on screen.

#### **Changing configuration**

	If there's need to change the settings - make sure to modify the configuration file stored withing the `CashServer\PluginConfigs\Resto.Front.Api.AutoClosingPlugin`; Or delete it from the folder, and on the next start - plugin will pull the settings from it's original folder;

### **Changelog**



