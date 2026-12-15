# Resto.Front.Api.EfstaPt

`Front.API` `PT`

1. [Requirements](#requirements)
2. [Description](#description)
3. [Technical documentation](#technical-documentation)
4. [EFR installation](#efr-installation)
5. [Plugin installation](#plugin-installation)
6. [Setting up the Syrve Office equipment](#setting-up-the-syrve-office-equipment)
7. [Features of work](#features-of-work)
8. [Common issues and troubleshooting](#common-issues-and-troubleshooting)
9. [Changelog](#changelog)

### **Requirements**

Actual version of the integration available only for **Syrve** 9.3.6 or higher.

**efsta EFR** must be installed and configured.

### **Description**

Designed for the Portugal (PT) region, this plugin provides **efsta** **EFR** integration for **SyrvePOS**, implementing new features in SyrvePOS:

- Exchange of documents with the tax authority at the end of the day or on a periodic basis in SAFT-PT format;
- Enables processing transactions accordingly to Portugal legislation, with fiscal document printed:\\
- **Simplified invoice** *(Fatura Simplificada)*;\\
- **Invoice with receipt** *(Fatura-Recibo)*;\\
- **Standart Invoice** *(Fatura)*;\\
- **Control ticket** *(Consulta de Mesa)*;\\
- **Transport document** *(Guia de Transporte)*;\\
- **Cancellation and correction via a return document** *(Nota de Crédito)*;\\
- **Session closing document**;

Also it enables the configuration and deployment of **efsta EFR** as equipment within the Syrve Office.

### **Technical documentation**

Before proceeding with the installation, review the following official resources provided by **efsta** to ensure aknowledge with regional requirements:

<div data-node="hintBlock" data-color="blue">

📃Documentation regarding the operational standards for invoices in Portugal;

</div>

<div data-node="hintBlock" data-color="blue">

📃Guide to the specific integration requirements for the Portuguese region;

</div>

<div data-node="hintBlock" data-color="blue">

📃User instructions for the initialization and setup of fiscal hardware in Portugal;

</div>

<div data-node="hintBlock" data-color="blue">

📃Instructions for navigating and managing the EFSTA system;

</div>

<div data-node="hintBlock" data-color="blue">

📃Advanced technical documentation;

</div>

### **EFR Installation**

Before pluign deployment an **efsta EFR** needs to be installed:

1. Follow the [link](https://public.efsta.net/efr/#/PT/) and download files;
    1. The installation is automated; Only open downloaded file and agree to all the licensing requirements;
2. Once installation completed, type `http://localhost:5618/` adress in browser;
3. In the configuration window, navigate to the **'Dados Básicos'(Basic information)** tab. Within this section, populate the mandatory fields with the `Tax ID` associated with the registrar, the `Establishment Name`, and the full `Location Address` (including City).

![image.png](attachments/861e7a76-eada-4c2a-a015-8f6bf68052d0_image.png)

1. Once the basic configuration is complete, navigate to the **'Perfil' (Profile)** tab. Re-enter the `Tax ID` and input the `API Key` provided by efsta.

![image.png](attachments/44f76823-d323-4c32-8604-358d19d83bec_image.png)

<div data-node="hintBlock" data-color="red">

❗This is required to ensure the certification details appear correctly on receipts and to successfully register the cash register with EFSTA.

</div>

1. Proceed to **'Controle'** tab and set up **ATCUD** with instuctions described in [User Guide](#technical-documentation) (p.14, section 5.5.2);
2. Return to the **'Status'** window and verify that the Recorder field displays as '<mark data-color="green">online</mark>'.

If the status is any other, review your configurations and ensure the **Badge** field in the **'Perfil'** tab is specified. If this field is blank, the Badge must be entered manually.

<div data-node="hintBlock" data-color="red">

❗Note that Badge value could be only obtainable from the equipment vendor or tax office.

</div>

### **Plugin installation**

1. Close **SyrvePOS** entirely before the installation;
2. Download the [efstaPTPlugin](https://downloads.syrve.online/plugins/Resto%20EfstaPt/) archive.
3. Navigate to the **../Front/Plugins/** directory and create a new folder named *Resto.Front.Api.efstaPTPlugin*. Extract the archive contents into this folder.
4. No manual modifications to the configuration file are required.
5. Launch **SyrvePOS**. Upon startup, the plugin will automatically initialize and create the **EFSTA [PT]** entity on the server.

### **Setting up the Syrve Office equipment**

Go to Administration>Equipments settings;\\

Add new device, choose **EFSTA [PT]** option

![image.png](attachments/89ed10cf-1e07-4ad6-91db-592e1fc31316_image.png){ width="445" }

Then configure cash registar number, name etc. ;\
Set **Payment types and registers** and **Tax categories** according to efsta EFR parameters;

<div data-node="hintBlock" data-color="red">

❗Following configuration, verify that **every menu item, modifier, and product** within your price list has a defined tax rate. This is a mandatory requirement for the **Efsta EFR** to successfully process orders.

</div>

Within the **Equipment Settings**, ensure that your **Terminal Name** consists exclusively of numeric characters. Since non-numeric characters may cause failures of configuration within the EFR system.\\

![image.png](attachments/0ee658ee-5639-4f55-8a73-57c4172a8c4c_image.png)

To enable invoice printing, the **"Print VAT invoices"** option must be active. The checkbox is located in the General Settings—>Store Settings.

![image.png](attachments/6b09e821-660f-44ef-82e7-dec5bf08fee0_image.png)

To print physical receipts printer needs to be associated to efsta cash register within Points of sale settings.

![image.png](attachments/db87aed0-22ed-406e-bf5e-745d37ebdd9d_image.png)

### **Features of work**

#### **Types of documents**

Under Portuguese law, several types of fiscal documents can be issued during order processing:

- Fatura Simplificada
- Fatura Recibo
- Fatura
- Nota de Crédito

To enable document printing, ensure the **"Fiscal Cheque"** button is active on the payment screen.

![iikoFront.Net_DvBsQaRRIZ.png](attachments/6cacf121-c125-4ff0-af7f-2684e13d0064_iikoFront.Net_DvBsQaRRIZ.png)

Things to know when printing document:

1. **Fatura Simplificada:** Can only be issued for amounts up to 100 EUR. (This limit is configurable in the equipment settings).
2. **Fatura-Recibo:** Can only be issued for amounts below 1000 EUR. (This limit is configurable in the equipment settings).
3. **Standard Invoice (Fatura):** Every transaction that's above 1000 EUR need to be followed with Fatura.

<div data-node="hintBlock" data-color="red">

❗It requires customer details to be printed: Company name, Addess, Tax registration reason code, but **TAX ID(NIF)** has a strict format. It must start with **"PT"** followed by 9 numeric characters.

</div>

![image.png](attachments/2a334410-9d04-494e-ae7b-8cef8c05783b_image.png)

1. Cash Payments: Under Portuguese law, cash payments are restricted to amounts above **3000 EUR**. (This threshold can be adjusted in the system settings).

#### **Logo printing in fiscal document**

If it's intended to have a logo on a receipt - it can be enabled in efsta cash registar settings withtin Syrve Office. All is needed just to specify the path to logo in appropriate fields:\\

![image.png](attachments/fdfc35e1-94d6-4942-a772-7934fbb7fd46_image.png){ width="444" }

#### **External EFR Host Configuration**

If installing the EFR directly on the SyrvePOS computer is not possible, a remote host may be used. This can be configured in the settings as follows:

- **Host URL:** Specify the IP address or network path of the remote EFR server.
- **Port:** Enter the designated communication port.

![image.png](attachments/401ec9dd-2023-486f-bfd5-d833308b3c54_image.png){ width="447" }

<div data-node="hintBlock" data-color="red">

❗Confirm that the port are accessible (open) on the host computer. This is necessary to allow SyrvePOS to establish connection with the EFR service.

</div>

#### **Document reprint**

If a reprint is required, navigate to the **'Closed Orders'** section. Locate and open the specific order, then select the **'Reprint'** option. The exact same Fatura will be printed as it've printed when order closed.

![image.png](attachments/3cff644d-a39b-4a33-8e52-c928af5a96c8_image.png)

#### **SAFT Report**

The SAFT report can be saved locally or sent directly via email.

<div data-node="hintBlock" data-color="gray">

**Local Export**

</div>

**SAFT REPORT save:** Store the report file directly on the computer.

![image.png](attachments/5eff9494-8acb-4f97-b4eb-d85da3b2df19_image.png)

<div data-node="hintBlock" data-color="gray">

**Email Configuration**

</div>

To send the report via email, configure these fields in the equipment settings:

![image.png](attachments/8697c424-5891-4008-8e09-242d028fb23c_image.png){ width="444" }

| **Web-Url** | Service endpoint for transmitting the report; |
| --- | --- |
| **Recipient** | Destination email address for the report; |
| **Subject** | Email title; optional; |
| **Description** | Body text for the email; optional; |
| **Api-token** | Leave this field empty for current versions; |

<div data-node="hintBlock" data-color="red">

❗**Web-Url Format:** Use the exact template:

`https://YourSyrveWebDomain/api/internal/mail/send` to prevent connection errors.

**Recipient:** Only a single email address is supported;

</div>

After configuring the settings, follow these steps to generate the report:

1. Within the opened window, choose the From and To dates for the report period.
2. Enter a name for the SAFT report archive in the provided field.

![image.png](attachments/119afe9f-b131-427c-a6c1-d98e09f1492a_image.png)

If the setup is correct, a confirmation message will appear on the screen indicating a successful process:

![image.png](attachments/3601ca0e-4cf6-4dab-9da3-ade59635574a_image.png)

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡Missing ATCUD error**

</div>

![image.png](attachments/fb9db9d5-ce41-4b7e-a0a1-cfcc57ec2307_image.png)

If this error occurs, verify that the document type that failed to print is enabled within the EFR system.

![image.png](attachments/2a8886bc-87af-4bbf-923e-7c6f5fe2556b_image.png)

In case any of needed document is missing, the issue must be resolved either within the **EFR configuration** or via the **Tax Authority portal (Tax Cabinet)**.

If the error persists after standard configuration, follow these steps:

- Open Syrve Office and navigate to equipment settings. Change the current Terminal Name.
- Close and relaunch SyrvePOS.
- Open a web browser and go to the configuration page at `localhost:5618`.
- Locate and press the `registar/open` button;

<div data-node="hintBlock" data-color="gray">

💡TAX Id Checksum error

</div>

![image.png](attachments/85ff771c-78b1-41b5-9116-1ec3803ebb5b_image.png)

Verify that the final digit of your **Tax ID (NIF)** is correct.

The 9th digit of a Portuguese Tax ID is a Control Digit (Checksum) used for mathematical validation. It calculates automatically, within that exact algorithm:

<details>
<summary><em>TAX Id represented as d₁​d₂d​₃d​₄d₅​d​₆d​₇d​₈</em><em><strong>d₉</strong></em><em>​</em></summary>

```typescript
Sum = (d₁ ​× 9)+(d₂ ​× 8)+(d​₃ × 7)+(d​₄ × 6)+(d₅​ × 5)+(d​₆ ​× 4)+(d​₇ ​× 3)+(d​₈ ​× 2)
Remainder = Sum\11
d₉ = 11 − Remainder
    (if result = 10, then 0)
```

```typescript
If Remainder > 10
    Sum₂ ​= Remainder × 11
    Sum - Sum₂​ = Remainder₂​
d₉ = 11 − Remainder₂​
    (if result = 10, then 0)
```

</details>

<div data-node="hintBlock" data-color="gray">

💡TAXID format error

</div>

![image.png](attachments/65b66819-4740-4743-bdb1-42e27a78b5a4_image.png)

If you receive a format error, verify that the Tax ID complies with [fiscal standards](#types-of-documents).

### **Changelog**

<div data-node="hintBlock" data-color="gray">

build 1.0.208 **[02 Oct 2026]**

</div>

- **[Bug fix  SOP-1232]** efstaPT. Correct address mapping in plugin;

<div data-node="hintBlock" data-color="gray">

build 1.0.207 **[22 Sep 2026]**

</div>

- **[Bug fix  SOP-1217]** EfstaPT. Combination of discount and tips results in #DIFF error;

<div data-node="hintBlock" data-color="gray">

build 1.0.205 **[26 Aug 2026]**

</div>

- **[Bug fix  SOP-1197]** EfstaPT. Returning order after printing a guest bill is causing error;

<div data-node="hintBlock" data-color="gray">

build 1.0.203 **[21 Aug 2026]**

</div>

- **[New feature  SOP-1148]** EFSTA PT: Improve the mechanism for requesting a fiscal receipt via the /render method;

<div data-node="hintBlock" data-color="gray">

build 1.0.203+2e11b7a474 **[20 Aug 2026]**

</div>

- **[New feature  SOP-1111]** EFSTA PT: Implement tip withdrawal on a fiscal receipt;

<div data-node="hintBlock" data-color="gray">

build 1.0.202+3e80875dd4 **[04 Aug 2026]**

</div>

- **[New feature  SOP-1142]** efstaPT. Returning from closed till shift;
- **[New feature  SOP-1111]** EFSTA PT: Implement tip withdrawal on a fiscal receipt;

<div data-node="hintBlock" data-color="gray">

build 1.0.196+bde8fc2e03 **[26 Jun 2026]**

</div>

- **[New feature  SOP-928]** EFSTA PT. Pre-check tips information from a previous order;
- **[New feature  SOP-991]** EFSTA PT: Improve the mechanics of invoice printing;
- **[New feature  SOP-1095]** EFSTA PT: Implementation of prepayment for the market;

<div data-node="hintBlock" data-color="gray">

build 1.0.184+9d6273ecb3 **[08 May 2026]**

</div>

- **[Bug fix  SOP-1068]** ECR(UA). The refund is always issued to the merchantID "1";

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 185 **[8 May 2026]**

</div>

- **[Bugfix  SOP-1063]** Refined wrong calculation of items when an order is partially returned;
- **[New feature  SOP-547]** Implemented direct SAFT file generation from the EFSTA registrar with an automated delivery to specified email via the Syrve Web API;

