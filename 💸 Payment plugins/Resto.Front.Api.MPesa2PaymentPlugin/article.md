# Resto.Front.Api.MPesa2PaymentPlugin

`Front.Api` `MENA`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapimpesa2paymentplugin-NgGIEvuv0vz?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapimpesa2paymentplugin-NgGIEvuv0vz?h=2-decsription)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapimpesa2paymentplugin-NgGIEvuv0vz?h=3-technical-documentation)
4. [Initial settings](https://pyrus.com/t#kb/article/restofrontapimpesa2paymentplugin-NgGIEvuv0vz?h=4-initial-settings)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapimpesa2paymentplugin-NgGIEvuv0vz?h=8-features-of-work)
6. Common issues and troubleshooting
7. Changelog

### **Requirements**

To use the integration Syrve version must be 9.3.6 or higher

### **Decsription**

Integration meant for the Republic of Kenya, that allows to pay Syrve orders via M-PESA payment system. Order coud be paid by C2B or M-PESA STK Push(Express), that requires a mobile confirmation.

### **Technical documentation**

<div data-node="hintBlock" data-color="blue">

[https://developer.safaricom.co.ke/apis](https://developer.safaricom.co.ke/apis)

</div>

- Official APIs Daraja 3.0 Documentation by **Safaricom**;

### **Initial settings**

#### **Installation**

1. Shut down the SyrvePOS before installing plugin;
2. Download **.zip** file with plugin;

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=d4f78568-b828-4084-8c18-f8587c33cbd6">Resto.Front.Api.MPesa2PaymentPlugin.V9Preview6.1.0.27.zip</a>
</div>

3. Unlock archive (File properties —> Unlock)
4. Unzip content into folder within **..\\Front\\Plugins** directory;

#### **Configuration**



```
	<setting name="Enable_c2b" serializeAs="String">
		<value>True</value>
	</setting>
	<setting name="Enable_express" serializeAs="String">
		<value>True</value>
	</setting>
```

| **Enable_c2b** | Consumer to Business payment method activation; |
| --- | --- |
| **Enable_express** | Setting that enables or disables STK Push payment means; |

```
	<setting name="BusinessShortCode" serializeAs="String">
		<value />
	</setting>
	<setting name="PollingAttempts" serializeAs="String">
		<value>3</value>
	</setting>
	<setting name="PollingDelaySeconds" serializeAs="String">
		<value>30</value>
	</setting>
```

| **BusinessShortCode** | Unique identifier for business payment authorization;<br>Obtainable via Safaricom company settings; |
| --- | --- |
| **PollingAttempts** | Total number of status check tries;<br>Better leave on low value (2-3) to prevent reaching API limits; |
| **PollingDelaySeconds** | Wait interval between attempts;<br>Better to keep that value on 20-30 seconds; |

```
	<setting name="CloudServiceUrl" serializeAs="String">
		<value>https://payments.syrvemena.com/demo-syrvepesa</value>
	</setting>
	<setting name="Username" serializeAs="String">
		<value>username</value>
	</setting>
	<setting name="Password" serializeAs="String">
		<value>numericpassword</value>
	</setting>
```

| **CloudServiceUrl** | BaseURL where C2B transaction records are stored;<br data-node="hardBreak">`https://payments.syrvemena.com/syrvepesa` - production URL;<br>`https://payments.syrvemena.com/demo-syrvepesa` - demo URL; |
| --- | --- |
| **Username** | Account name for authorizing access to stored data; |
| **Password** | Account password for authorizing access to stored data; |

```
	<setting name="ConsumerKey" serializeAs="String">
		<value />
	</setting>
	<setting name="ConsumerSecret" serializeAs="String">
		<value />
	</setting>
```

| **ConsumerKey** | Unique identifier obtained from Safaricom; |
| --- | --- |
| **ConsumerSecret** | Private security key obtained from Safaricom; |

```
	<setting name="MPesaBaseUrl" serializeAs="String">
		<value>https://sandbox.safaricom.co.ke</value>
	</setting>
	<setting name="CallBackURL" serializeAs="String">
		<value>https://payments.syrvemena.com</value>
	</setting>
```

| **MPesaBaseUrl** | Primary HTTP address for M-PESA API communication; |
| --- | --- |
| **CallBackURL** | Web address for receiving C2B transaction result data; |

```
	<setting name="AccountReference" serializeAs="String">
		<value />
	</setting>
	<setting name="TransactionDesc" serializeAs="String">
		<value />
	</setting>
	<setting name="PassKey" serializeAs="String">
		<value />
	</setting>
```

| **AccountReference** | Short ID shown to customers during payment; |
| --- | --- |
| **TransactionDesc** | Brief note or comment for the payment request; |
| **PassKey** | Secret code needed to send push requests., obtainable via company settings within Safaricom; |

#### **Setting up the Syrve Office payment means**

Go to **Retail Sales —>Payment types —>Add...** where the two payment methods must be configured.

\
	**M-PESA C2B:**

<img src="https://files.pyrus.com/services/kb?Id=52365541-533c-4373-a0fa-2abf7b59148e" alt="image.png" width="918" height="557">

	**M-PESA Express:**

<img src="https://files.pyrus.com/services/kb?Id=1793af6d-7f62-40ab-9b07-c8a5ac4cc86e" alt="image.png" width="918" height="557">

### **Features of work**

#### **Refunds**

On SyrvePOS refunds could be done without any request; The cashier can give change in cash;

Refund on M-PESA's side must be proceeded via personal account;

### **Common issues and troubleshooting**

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9 Preview6 1.0.27 **[7 Apr 2026]**

</div>

- **[New feature | SOP-958]** Enhaced the OLAP sales report information output;
- **[New feature | SOP-957]** Implemented the STK Push (M-PESA Express) payment;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 1.0.22 **[18 Feb 2026]**

</div>

- **[Release | SOP-767]** Release of plugin that capable to handle the C2B payments;



