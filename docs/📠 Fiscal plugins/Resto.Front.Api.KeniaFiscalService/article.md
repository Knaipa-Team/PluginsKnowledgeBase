# Resto.Front.Api.KeniaFiscalService

`Front.API` `KE`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=3-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=4-installation)
5. [Configuration](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=5-configuration)
6. [Settins in Syrve Office](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=8-settings-in-syrve-office)
7. [Features of work](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=9-features-of-work)
8. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=12-common-issues-and-troubleshooting)
9. [Changelog](https://pyrus.com/t#kb/article/restofrontapikeniafiscalservice-LMN0tBRJ0iU?h=13-changelog)

## **Requirements**

- SyrvePOS version compatible with API V9Preview4 (check [supported versions](https://syrve.github.io/front.api.doc/versioning.html));
- Tax account registered on the ETIMS (Electronic Tax Invoice Management System) portal;
- Java Runtime Environment (JRE) or Java Development Kit (JDK) installed on the PC;
- ETIMS service must be launched locally on the computer;

## **Description**

The Kenia Fiskal Service plugin integrates SyrvePOS with the Kenyan ETIMS (Electronic Tax Invoice Management System) for invoice reporting and fiscalization.

The plugin does not create a cash register entity. Instead, it automatically transfers all sales from virtual cash registar receipts from SyrvePOS to the ETIMS service for tax compliance and invoice registration.

## **Technical documentation**

<div data-node="attachmentsGroup">
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=587c7284-322b-4905-a127-399ee878ec25">VSCU_Specification_Document_v2.0.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=4772c806-4ba4-4e5b-ab9a-390d96552966">OSCU_VSCU_Step-by-Step_Guide-on-how-to-sign-up.pdf</a>
<a data-node="attachment" href="https://files.pyrus.com/services/kb?Id=388d0231-665e-4aa7-aa63-bb1d696bdf66">TIS-for-OSCU--VSCU-Technical-Specifications-v2.0.pdf</a>
</div>

## **Installation**

1. Turn off SyrvePOS before deploying the plugin;
2. Download the archive with KeniaFiscalService;
3. Move files from archive to *"Resto.Front.Api.KeniaFiscalService"* folder, that must be created in **../Front/Plugins/** directory;
4. Modify the configuration file of the plugin:

```
   <setting name="Endpoint" serializeAs="String">
     <value>http://localhost:9090</value>

   <setting name="DeviceSerialNumber" serializeAs="String">
     <value>TX0C0000</value>

   <setting name="Tin" serializeAs="String">
     <value>P000000000D</value>

   <setting name="BranchId" serializeAs="String">
     <value>00</value>

   <setting name="CMCKEY" serializeAs="String">
     <value>D0B000EDFBE00000B0DC0DA000A00000E0000C00000D0D0D000F</value>

   <setting name="DebugMode" serializeAs="String">
     <value>False</value>

   <setting name="DefaultVat" serializeAs="String">
     <value>B</value>

   <setting name="RegistrantId" serializeAs="String">
     <value>00000</value>

   <setting name="RegistrantName" serializeAs="String">
     <value>CompanyName</value>

   <setting name="ModifierName" serializeAs="String">
     <value>00000</value>

   <setting name="ModifierId" serializeAs="String">
     <value>CompanyName</value>

   <setting name="SurchargePrefixName" serializeAs="String">
     <value>Surcharge</value>

   <setting name="AllowedPinPrefixes" serializeAs="Xml">
       <string>A</string>
       <string>P</string>


   <setting name="QrCodeURL" serializeAs="String">
     <value>https://etims.kra.go.ke/common/link/etims/receipt/</value>
```

5. Launch SyrvePOS after configuration is complete;

## **Configuration**

### **Configuration Fields**

| **Setting Name** | **Description** |
| --- | --- |
| **Endpoint** | The HTTP address where the locally launched ETIMS service is running (default: http://localhost:9090). |
| **DeviceSerialNumber** | Fiscal device serial number obtained from ETIMS portal. |
| **Tin** | Tax Identification Number obtained from ETIMS portal. |
| **BranchId** | Branch identifier registered on ETIMS portal. |
| **CMCKEY** | Cryptographic Master Key obtained from ETIMS portal. |
| **DebugMode** | Enable for troubleshooting.<br>Change only during development or troubleshooting. |
| **DefaultVat** | The exact name of the Tax Category from Syrve Office that will be used as default for all items.<br><mark data-color="red">❗**must match a configured tax category exactly**</mark> |
| **RegistrantId** | Authorization identifier obtained from ETIMS portal. Identifies the person/role responsible for invoice approval |
| **RegistrantName** | Authorization name corresponding to RegistrantId. Displayed on invoices as the authorized representative |
| **ModifierId** | Value registered on ETIMS portal. |
| **ModifierName** | Value registered on ETIMS portal. |
| **SurchargePrefixName** | Prefix name for surcharge/markup items when they are separated on invoice. |
| **AllowedPinPrefixes** | Array of allowed PIN prefixes for customer identification. |
| **QrCodeURL** | Optional URL for QR code generation. |

### **Obtaining Configuration Values**

All ETIMS-specific values (**DeviceSerialNumber**, **Tin**, **BranchId**, **CMCKEY**, **RegistrantId**, **RegistrantName**) must be obtained by registering your tax account on the ETIMS portal.

## **Settings in Syrve Office**

The plugin does not require a separate equipment configuration in Syrve Office. But all the dishes must have tax categories configured.

The **DefaultVat** field must contain the exact name of a Tax Category configured in your Syrve Office. Tax category names should include a format like `"B+2"` where the letter identifies the tax rate group and the number represents additional tourist tax;

<div data-node="hintBlock" data-color="red">

	❗ Verify the exact spelling and case of your tax category name in Syrve Office before entering it in the configuration file. \
Only one tax category with the specified name should exist to avoid ambiguity.

</div>

<img src="https://files.pyrus.com/services/kb?Id=b512c8c1-d899-45b6-b366-167729873c20" alt="image.png" width="1919" height="978">

## **Features of work**

### **Service Initialization Check**

A button labeled **"Kenya Fiscal Service initialization"** is available in the Plugins Menu. Use this button to verify the plugin connection to ETIMS and confirm proper initialization;

<img src="https://files.pyrus.com/services/kb?Id=8288e199-36f6-4942-bc6a-ac2d4acaa8cc" alt="image.png" width="1920" height="1080">

Displays initialization information including ResultCode and ResultDate from ETIMS;

### **Invoice Data Storage**

- The plugin maintains a local database(*CashServer\\EntitiesStorage\\Plugins\\Resto.Front.Api.KeniaFiscalService*) to store invoice and receipt information;
- Order details are cached locally before transmission to ETIMS;
- Failed invoice transmissions are logged for troubleshooting and manual resending;

<img src="https://files.pyrus.com/services/kb?Id=1eae2ffa-ea63-44ec-bc5a-c35de1e06093" alt="image.png" width="1608" height="356">

## **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡 Plugin initialization fails or shows error on startup**

</div>

Possible causes:

- Plugin configuration file is corrupted or incomplete;
- Required ETIMS credentials are missing or invalid;
- License module ID mismatch;
- SyrvePOS version is incompatible with plugin;

**Solution:**

- Verify all configuration fields are correctly filled;
- Confirm all ETIMS credentials are valid and obtained from ETIMS portal;
- Check that SyrvePOS version is compatible with API V9Preview4;
- Review plugin logs for specific error messages;
- Reinstall the plugin if corruption is suspected;
- Unlock the dll files in Windows Explorer.

<div data-node="hintBlock" data-color="gray">

**💡Plugin fails to transmit invoices or returns connection error**

</div>

Possible causes:

- ETIMS service is not launched on the computer;
- ETIMS service is not listening on the configured endpoint;
- Network connectivity issue between SyrvePOS and ETIMS service;
- Firewall or antivirus blocking HTTP communication on port 9090 (default);

**Solution:**

- Start the ETIMS service;
- Verify that Java Runtime Environment is installed and working correctly;
- Confirm that the **Endpoint** setting matches the ETIMS service address (default: http://localhost:9090);
- Check Windows Firewall to ensure port 9090 is open for local network communication;
- Restart both the ETIMS service and SyrvePOS;

<div data-node="hintBlock" data-color="gray">

**💡Tax category not found or DefaultVat mismatch**

</div>

Possible causes:

- The **DefaultVat** value does not match any tax category name in Syrve Office;
- The tax category was deleted or renamed in Syrve Office after configuration;
- Multiple tax categories with the same name exist in Syrve Office;

**Solution:**

- Go to Syrve Office and verify the exact name of your tax category;
- Update the **DefaultVat** setting in the plugin configuration file to match the exact spelling and case;
- Ensure only one tax category has the name you specified;

<div data-node="hintBlock" data-color="gray">

**💡 Customer PIN validation error or rejected PIN**

</div>

Possible causes:

- Customer PIN does not start with allowed prefix (default: A or P);
- Customer PIN is empty or exceeds 11 characters;
- Customer PIN contains invalid characters;

**Solution:**

- Keep PIN length equal or less 11 characters;
- Update the **AllowedPinPrefixes** setting if different prefixes are required;

<div data-node="hintBlock" data-color="gray">

**💡 Item code validation error: "code length must be between 1 and 10"**

</div>

Possible causes:

- Product code in SyrvePOS exceeds 10 characters;
- Product code is empty or improperly configured;

**Solution:**

- Review product codes in Syrve Office and ensure they are between 1 and 10 characters;
- Contact ETIMS administrator if specific longer codes are required;
- Reconfigure product codes to meet the 1-10 character requirement;

## **Changelog**

V9Preview4 build 1.0.16 **[20 Jul 2026]**

- Fix with the matching the printed invoice number with ETIMS internal receipt number;



