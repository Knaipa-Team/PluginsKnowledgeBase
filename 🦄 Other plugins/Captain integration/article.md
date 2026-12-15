# Captain integration

1. [Requirements](https://pyrus.com/t#kb/article/captain-integration-RmBR5fka5WN?h=1)
2. [Description](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=3-technical-documentation)
4. [Communication from Syrve to Captain.AI](https://pyrus.com/t#kb/article/captain-integration-RmBR5fka5WN?h=4-communication-from-syrve-to-captainai)
5. [Features of work](https://pyrus.com/t#kb/article/captain-integration-RmBR5fka5WN?h=7-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapidatecscashregisterplugin-BOTkOD3y8Cl?h=8-changelog)

### Requirements

1. Registration at [https://manager.captain.ai/](https://manager.captain.ai/)
2. Availability of Syrve POS, with an installed web office, and a configured call center in the web office.
3. Configured delivery module in Syrve (present at all stands by default)
4. You need to download and install the Captain Driver (for delivery men) and Captain Dispatch (for dispatchers) programs on your phone.
5. Activated API transport for Syrve (you can activate it in the Syrve App)
6. Before starting work, you must configure the initial integration according to the attached document: [https://captainai.notion.site/Onboard-a-New-Store-1d97337762534df8adebc89a696ab64e](https://captainai.notion.site/Onboard-a-New-Store-1d97337762534df8adebc89a696ab64e) 

The document describes the process of creating a store in the Captain service, as well as integration settings on the Captain side.

### Description

The integration is configured to create a connection between Syrve POS and the Captain delivery tracking and distribution system.

### Technical documentation 

[https://captainai.notion.site/L3-Support-Guide-Captain-AI-Integration-215654cdca3a80f5adb4e44da8076030](https://captainai.notion.site/L3-Support-Guide-Captain-AI-Integration-215654cdca3a80f5adb4e44da8076030)

Captain AI User Manuals

1. Captain Driver App user manual: [https://captainai.notion.site/Driver-App-User-Manual-](https://captainai.notion.site/Driver-App-User-Manual-)138ef94ab1764e5e9cce9c1c6b6c7b2e

2. Captain Manager Portal user manual: [https://captainai.notion.site/Manager-Portal-User-Manual-](https://captainai.notion.site/Manager-Portal-User-Manual-)1d5654cdca3a80f3a4f2e74fb86d974e

3. Captain Manager Portal Driver App Settings: [https://captainai.notion.site/Manager-Portal-Driver-App-Settings-](https://captainai.notion.site/Manager-Portal-Driver-App-Settings-)Release-15ec1742d144461a93d61b25fa78215a

4. Captain Manager Portal Auto Dispatch Strategies: [https://captainai.notion.site/Manager-Portal-Auto-Dispatch-](https://captainai.notion.site/Manager-Portal-Auto-Dispatch-)Strategies-5b9f320ee23349e69bd2aab6fff2869d

5. Captain Dispatch App user manual: [https://captainai.notion.site/Dispatch-App-User-Manual](https://captainai.notion.site/Dispatch-App-User-Manual-) 113654cdca3a80218be8e94d9a4e452e

### Communication from Syrve to Captain.AI

#### Webhook - DeliveryOrderUpdate

This webhook is used for the purpose of both creating and updating orders on Captain.AI. Only orders that are considered delivery orders are processed (iforder. orderType.orderServiceType is equal to DeliveryByCourier). Please see ‘Technical Reference - Delivery Schema’ for what fields are consumed by Captain.AI.

#### Webhook - PersonalShift

This webhook is used for the purpose of clocking in/out drivers. Please see ‘Technical Reference - Personal Shift’ for what fields are consumed by Captain.

AI.

Integration setup

1. Go to Live API settings page

<img src="https://files.pyrus.com/services/kb?Id=218aba8c-a7fd-4f6e-a7af-5ae80197fe43" alt="image.png" width="1182" height="495">



2. Add a new integration using the "+ Add integration" button

<img src="https://files.pyrus.com/services/kb?Id=cfa1002c-fab6-4f69-8b43-d651354bb9db" alt="image.png" width="1198" height="230">



3. You need to add a new integration with the Captain service 

<img src="https://files.pyrus.com/services/kb?Id=27845cf4-ebd0-4bf4-8801-bab14d3a3109" alt="image.png" width="1194" height="600">

Please note: you must select those points of sale that will connect to Captain; you must always enter the following in the URl field: [https://integrations.captain.ai/webhooks/syrve](https://integrations.captain.ai/webhooks/syrve)

You also need to check all the checkboxes which are shown in the screenshot above, and you also need to mark the “send” checkbox in the Personal shifts section.

4. Authentication token must be entered from the Captain's personal account. This field is called Partners Secret Key in Captain settings
5. It is necessary to create employees in Syrve Office who will be automatically transferred to Captain immediately after integration is completed.

Please note: employees must have the position Driver, they must also have a link to specific retail outlets, entered an email (using which they will also register and log in to Captain Driver), and a PIN code must be created for them to login to Syrve POS.

```
Important! You must immediately fill in all the required fields when creating an employee.
If any field is not filled in, Captain will not add this employee to its system, and it will be necessary to
create a new employee.
```

### Features of work

1. For the integration to work on the Syrve side, you need to create, or accept through an external system, an order at the call center in the Syrve web office, after which you need to distribute it to the retail outlet. But Syrve POS of the point of sale needs to accept the order, send it for cooking and assign the appropriate Driver, after which in the Captain Dispatch application the dispatcher will have to distribute the order to the appropriate Driver.
2. All order transactions carried out on the Captain side will be broadcast in real time on the Syrve POS of the retail outlet. For example, the following statuses will be transmitted: “delivery”, “delivered”, “cancelled”



