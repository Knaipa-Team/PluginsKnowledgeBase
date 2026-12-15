# Resto.Front.Api.ZatcaCashRegisterSA

`Front.API` `MENA`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=2-description)
3. [Techincal documentation & resources](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=3-techincal-documentation-resources)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=4-installation)
5. [Initial settings](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=5-initial-settings)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=9-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=13-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=14-changelog)

### **Requirements**

1. Version of Syrve must be 8.7.7. or higher;
2. Tax account registered in Fatoora Portal;
3. Windows dependencies must be up-to-date:
    - Microsoft® .NET Framework Runtime 4.8
    - Microsoft® SQL Server® Compact 4.0 SP1
    - Microsoft® Visual C++ Redistributable Runtimes
    - Microsoft® Points of Service

### **Description**

The plugin facilitates the transmission of XML e-invoices from SyrvePOS to the ZATCA Fatoora Portal, enabling the formal registration and fiscalization of all orders.

The plugin supports offline functionality: if a stable internet connection is unavailable, orders are automatically saved to a local database. These pending transactions are then queued for transmission via API once connectivity is restored, ensuring no data loss.

### Techincal documentation & resources

- ZATCA User manual:

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=edc92082-472f-4df7-8def-424b79075c7e">Fatoora_Portal_User_Manual_English.pdf</a>
</div>

- Official Knowledge Center of Zakat, Tax and Custom Authority©:\\\
[https://zatca.gov.sa/en/HelpCenter/](https://zatca.gov.sa/en/HelpCenter/)

### **Installation**

1. Shutdown SyrvePOS before installing;
2. Download archive with [ZatcaCashRegister](https://downloads.syrve.online/plugins/Resto%20ZatcaCashRegister/);
3. Unzip and move files into **..Front\\Plugins\\Resto.Front.Api.ZatcaCashRegister** directory;

### **Initial settings**

#### **Configuration file**

- Configuration file mostly has to be filled with information from ZATCA Fatoora Portal (such as CRN, SerialNo, Tax Mapping etc.)

But there's settings, that do not relate to Fatoora Portal:

1.

```xml
<setting name="SaveXml" serializeAs="String">
    <value>True</value>
</setting>
```

```
<setting name="EnableDeveloper" serializeAs="String">
    <value>False</value>
</setting>
```

```xml
<setting name="ConnectionTimeout" serializeAs="String">
    <value>7</value>
</setting>
```

| **SaveXML** | Enables local saving of XML e-invoices; |
| --- | --- |
| **EnableDeveloper** | This mode should remain disabled; |
| **ConnectionTimeout** | Defines duration in seconds SyrvePOS will attempt to connect to ZATCA; |

<div data-node="hintBlock" data-color="red">

❗Saved XMLs are stored in:

> **%appdata%\\Syrve\\CashServer\\EntitiesStorage\\Plugins[ZatcaFolderName]\\storage**

All cached XML files are automatically deleted once the till shift is closed. If you require specific XML files for troubleshooting, it must've been moved to a different location before the shift is finalized.

</div>

1. **Payment mapping settings**

Whenever order is paid via any payment method, it must be specified in the invoice:

```xml
	<cac:PaymentMeans>
		<cbc:PaymentMeansCode>10</cbc:PaymentMeansCode>
		<cbc:InstructionNote>Payment to goods in order.</cbc:InstructionNote>
	</cac:PaymentMeans>
```

Where 10 - Cash, 30 - Cashless payment method, 48 - Bank cards, etc.

And **PaymentTypes** is responsible for output of **PaymentMeansCode** in ZATCA e-invoice. The  `MappingPaymentTypesByName` setting defines which algorithm will be used to define payment method and output appropriate code in the invoice:

- **Mapping by payment kind**: Set `False` to *MappingPaymentTypesByName*; Setup the *PaymentTypes* according to sample below;

```xml
   <setting name="PaymentTypes" serializeAs="Xml">
    <value>
     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <string>Cash|10</string>
      <string>Card|48</string>
      <string>Credit|30</string>
      <string>External|48</string>
      <string>API PaymentKind|UNCL4461 code</string>
     </ArrayOfString>
    </value>
   </setting>
   <setting name="MappingPaymentTypesByName" serializeAs="String">
    <value>False</value>
   </setting>
```

In this case, the payment methods will be mapped, mathcing the API payment kinds.\\\
As example: Bank Cards (Syrve Office payment TYPE) -> Card (API payment KIND) -> 48 (Bank cards payment, according to the UNCL4461 payments code)

\\\
If enstablishment need to specify the code exclussively for each payment type used within SyrvePOS, the other mapping algorithm could be used:

- **Mapping by payment method name**: Set `true` to *MappingPaymentTypesByName*; Match the payment method name with PaymentMeans code(UNCL4461);

```xml
   <setting name="PaymentTypes" serializeAs="Xml">
    <value>
     <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <string>Cash Payment|10</string>
      <string>BC|48</string>
      <string>Syrve Office Payment Method Name|UNCL4461 code</string>
     </ArrayOfString>
    </value>
   </setting>
   <setting name="MappingPaymentTypesByName" serializeAs="String">
    <value>True</value>
   </setting>
```

#### **Certificates**

Once the plugin is installed, the security credentials must be generated to establish a trusted connection with ZATCA

Within SyrvePOS Navigate to **Plugins > Zatca CR > Create private key and request**; It'll generate unique **PrivateKey**;

Then press the *Create compiliance & production certificate* button, The system will prompt you for the One-Time Password (OTP) obtained from the ZATCA Fatoora Portal. Upon successful authentication, the plugin automatically retrieves and stores the certificate data locally in **EntitiesStorage** directory.

When Certificates registered - plugin creates the ***zatca_certificates_enc.json*** file in

```plaintext
%appdata%\\Syrve\\CashServer\\PluginConfigs\\[ZatcaFolder]
```

And System variables (**ZatcaAesIV** and **ZatcaAesKey**, that contain encrypted values) appear in *Advanced system settings*:

<img src="https://files.pyrus.com/services/kb?Id=27c0522b-bec1-4391-8b16-966489ad7c88" alt="image.png" width="618" height="585">

<div data-node="hintBlock" data-color="red">

❗File isn't exportable, and cannot be decrypted. After deleting variables\\\\reinstalling OS\\\\losing the certificates file - all certificates need to be obtained again;

First start **always** needs to be as Administrator; If not - plugin will return error;

Once certificates file is created - SyrvePOS could start as usual.

</div>

#### **Setting up the Syrve Office equipment**

The ZATCA Plugin used exclusively for generating and transmitting e-invoices; It does not function as a standalone Point of Sales interface. A **Virtual Cash Register** must be configured within Syrve Office to handle the sales.\\\
\\\
In the Point of Sale settings, a printer must be selected for the physical output.

<img src="https://files.pyrus.com/services/kb?Id=f07ec07d-a0a5-4d6b-aec3-912fd1e348ec" alt="image.png" width="709" height="272">

> ZATCA plugin generates and injects the Base64-encoded QR code onto the footer of default receipt template.

### **Features of work**

#### **Certificates management via UI**

Plugin implements two new the UI control buttons

<img src="https://files.pyrus.com/services/kb?Id=4f43d585-64cc-4495-888f-ffa4364c9368" alt="image.png" width="1920" height="1080">

**Show expiration date of certificate**

Triggers a function that displays the expiration dates for both the Compliance (CCSID) and Production (PCSID) certificates.

**Renew production certificate**

If a certificate needs to be renewed, use the *Renew production certificate* button. This process requires completing the same steps as the initial onboarding described in the **[Certificates](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=7-certificates)**[ ](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=7-certificates)chapter.

#### **Offline Mode**

If sending order to the ZATCA failed(due to internet connection problem, or unavailability of ZATCA portal) -  unsent orders are automatically stored in a local database at the following path:

```plaintext
%appdata%\\Syrve\\CashServer\\EntitiesStorage\\Plugins\\[ZatcaFolder]\\Resto.Front.Api.ZatcaCashRegSA\\Resto.Front.Api.ZatcaCashRegSA.sdf
```

This local record preserves all necessary metadata, allowing QR code to be generated and printed immediately. Once a stable connection is restored, the plugin automatically retrieves these cached orders and transmits them to the ZATCA portal and E-invoice storage service.

In order ZATCA is not accessible, the invoices save in the database in 'Orders' table. Once connection restored - the plugin pulls data from database and sends order to ZATCA.

<img src="https://files.pyrus.com/services/kb?Id=2ff7e4c7-7aa2-4309-8f35-74005b9a5693" alt="image.png" width="1863" height="601">

E-invoce service has the same send queue, and it also stores offline, in case service is unreachable or internet connection is absent:

<img src="https://files.pyrus.com/services/kb?Id=e7e04060-45c8-4e47-8e2d-c44d1155bbbc" alt="image.png" width="517" height="279">

Untransmitted orders could be observed via **ZATCA CR Queue** function within SyrvePOS interface

<img src="https://files.pyrus.com/services/kb?Id=80291098-d513-4cc6-983b-8b6dea04fe84" alt="image.png" width="1920" height="1080">

#### **Verifying order transmission**

The fastest method to confirm order transmission is to inspect the plugin's **.log** file and search for the specific entry appearing immediately after the BASE64-encoded `invoice`:

```json
[2026-01-14 14:05:14,030]  INFO [15] - (File: ZatcaCashRegPlugin.cs, line: 35), Function :: DebugEventSubscribe :: (ZatcaParser) => SendDirectRequest.Response :: ResponseStatus: Completed / StatusCode Accepted
{....,"reportingStatus":"REPORTED"}:
```

The **"REPORTED"** status serves as confirmation that the e-invoice has been successfully transmitted and accepted by the ZATCA Fatoora Portal.

Verify the order was sent to the E-invoice service, is possible only via database e-invoices table.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡Plugin doesn't start**

</div>

Possible reasons:

- Configuration file haven't filled\\\\ haven't  filled correctly(reason could be observed in logs);
- Plugin files are locked; Ensure none of the **.dll** files are locked:

<img src="https://files.pyrus.com/services/kb?Id=222e4a55-5651-4ba8-aa02-bcbde2eb0b40" alt="image.png" width="323" height="133">

- Plugin files are corrupt(deleted by accident, by Microsoft Defender etc.)

<div data-node="hintBlock" data-color="gray">

**💡Plugin fails to start, returning error**

</div>

```
[2026-03-18 03:38:28,083] ERROR [29] - (File: ZatcaChequeTaskProcessor.cs, line: 62), Function :: BeforeDoCheckAction :: The ADO.NET provider with invariant name 'System.Data.SqlServerCe.4.0' is either not registered in the machine or application config file, or could not be loaded. See the inner exception for details.: ERROR: The ADO.NET provider with invariant name 'System.Data.SqlServerCe.4.0' is either not registered in the machine or application config file, or could not be loaded. See the inner exception for details.
Unable to find the requested .Net Framework Data Provider.  It may not be installed.
```

- Update all of the dependencies list from the [Requirements](https://pyrus.com/t#kb/article/restofrontapizatcacashregistersa-UprYRpjwFiu?h=1-requirements) chapter;

<div data-node="hintBlock" data-color="gray">

**💡Certificates doesn't load**

</div>

<img src="https://files.pyrus.com/services/kb?Id=9d133712-6e30-495a-b4d8-58f8da931422" alt="iikoFront.Net_FD28As390r.jpg" width="1920" height="1080">

- Ensure that *zatca_certificates.json* exist in appropriate folder and contain all the required information;
- Certificates expired and have to be updated;

<div data-node="hintBlock" data-color="gray">

**💡NOT_REPORTED status of order's transmission**

</div>

Possible causes:

- Incorrect amount of order sum;
- XML is incorrectly formatted(due to lack of\\\\wrong  information in config file);
- POS deleted in the fiscal system;

### Changelog

<div data-node="hintBlock" data-color="gray">

build 2.0.125 **[16 Oct 2026]**

</div>

- **[New feature  SOP-1242]** ZatcaCashRegister. Change values when generating an invoice;

<div data-node="hintBlock" data-color="gray">

build 2.0.124 **[07 Oct 2026]**

</div>

- **[New feature  SOP-1230]** ZatcaCashRegister: Change the method to sending terminal status information.;

<div data-node="hintBlock" data-color="gray">

build 2.0.116 **[05 Oct 2026]**

</div>

- **[New feature  SOP-1221]** ZatcaCashRegister: Modify the method for handling receipt printing.;

<div data-node="hintBlock" data-color="gray">

build 2.0.115 **[05 Oct 2026]**

</div>

- **[New feature  SOP-1249]** ZatcaCashRegister. Upgrade API version;

<div data-node="hintBlock" data-color="gray">

build 2.0.111 **[23 Sep 2026]**

</div>

- **[New feature  SOP-1225]** ZatcaCashRegister: Modify the logic for sending requests to the fiscal plugin when configuration errors occur.;

<div data-node="hintBlock" data-color="gray">

build 2.0.105 **[21 Sep 2026]**

</div>

- **[New feature  SOP-1163]** ZatcaCashRegister: modification of the E-invoice service;

<div data-node="hintBlock" data-color="gray">

build 2.0.101 **[16 Sep 2026]**

</div>

- **[New feature  SOP-1207]** ZatcaCashRegister: Improvements to the mechanics for monitoring locations and clearing orders in the plugin database;

<div data-node="hintBlock" data-color="gray">

build 2.0.95 **[22 Aug 2026]**

</div>

- **[Bug fix  SOP-1147]** ZatcaCashRegister: Error sending invoice to E-invoice service;

<div data-node="hintBlock" data-color="gray">

build 2.0.93 **[22 Aug 2026]**

</div>

- **[New feature  SOP-1155]** ZatcaCashRegister: Improvements to the plugin's logging and notification mechanism;

<div data-node="hintBlock" data-color="gray">

build 2.0.92 **[22 Aug 2026]**

</div>

- **[New feature  SOP-1138]** ZatcaCashRegister: Improvements to the display of error notifications;

<div data-node="hintBlock" data-color="gray">

V9 Preview5 build 2.0.91+095f4a965d **[11 Aug 2026]**

</div>

- **[New feature  SOP-1113]** ZatcaCashRegister: Developing logic for sending fiscal device status;

<div data-node="hintBlock" data-color="gray">

V9Preview5 build 2.0.89+d380f21485 **[10 Aug 2026]**

</div>

- **[New feature  SOP-1158]** Zatca. Implement Exception handling for HTTP error;
- **[New feature  SOP-1113]** ZatcaCashRegister: Developing logic for sending fiscal device status;
- **[New feature  SOP-1116]** ZatcaCashRegister: Improved plugin for printing invoice copies from QR codes;
- **[New feature  SOP-913]** Resto.Front.Api.ZatcaCashRegister. Implementing surcharge function;
- **[New feature  SOP-1123]** ZatcaCashRegister:Fix the output of logging information;
- **[New feature  SOP-1098]** ZatcaPlugin: Add fiscal receipt ID to ExternalData;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.56+cd2a1f7f02 **[24 Jun 2026]**

</div>

- **[New feature  SOP-1104]** ZatcaCashRegister: Implement a config validator in a plugin;
- **[New feature  SOP-1106]** ZatcaPlugin: Implement automatic database data cleaning;
- **[Bug fix  SOP-1107]** Zatca: Base growth error over a short period;
- **[New feature  SOP-1101]** ZatcaCashRegister: Add a window when an error occurs on the plugin side;
- **[Bug fix  SOP-1097]** ZatcaPlugin: Change the invoice transfer logic in EInvoice;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.34 **[23 Apr 2026]**

</div>

- **[Bug fix  SOP-1047]** Fixed an issue where a QR code added by third-party plugins (e.g. loyalty plugins) was being printed twice on the receipt when used alongside the Zatca plugin;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.33 **[24 Feb 2026]**

</div>

- **[Bugfix  SOP-936]** Removed test credentials from the **.config** file;\\
- **[New feature  SOP-654]** Enhanced e-invoice processing with a new queuing mechanism.\\\
E-invoice data is now stored in a dedicated database table for better reliability;\\
- **[Bugfix  SOP-949]** Fixed an issue where e-invoices failed to generate for large orders or orders with discounts. Order and e-invoice details are now stored in **CustomData** to ensure stability.

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.25 **[30 Jan 2026]**

</div>

- **[New feature  SOP-899, SOP-916]** Advanced payment mapping added; Allowing configure the PaymentMeans in ZATCA e-invoice;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.24 **[30 Jan 2026]**

</div>

- **[New feature  SOP-711]** Implemented encryption mechanism for ZATCA certificates file, defusing security vulnerablity;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.22 **[29 Jan 2026]**

</div>

- **[New feature  SOP-900]** Corrected PIH(Previous InvoiceHash) logic: null PIH only appears in fisrt order;

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.19 **[15 Jan 2026]**

</div>

- **[Bugfix  SOP-910]** Integrated Gzip compression for Hexadecimal entries in local DB to reduce record size. This prevents errors previously caused by large database entries for complex orders.

<div data-node="hintBlock" data-color="gray">

V8 build 2.0.18 **[7 Jan 2026]**

</div>

- **[New feature  SOP-780]** Plugin refacturing was made; Implemented a new data management logic, transitioning from standard DBMS calls to Entity Framework (EF).

