# Resto.Front.Api.EfstaFr

`Front.API` `FR`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=2-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=3-technical-documentation)
4. [EFR configuration](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=4-efr-configuration)
5. [Plugin installation](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=5-plugin-installation)
6. [Setting up the Syrve equipment](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=6-setting-up-the-syrve-office-equipment)
7. [Features of work](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=7-features-of-work)
8. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=11-common-issues-and-troubleshooting)
9. [Changelog](https://pyrus.com/t#kb/article/restofrontapiefstafr-FFEGNW6LzYN?h=12-changelog)

### **Requirements**

Actual version of integration requires **Syrve** version 9.3 or higher.

The **efsta EFR** must be installed and configured.

### **Description**

Developed specifically for the **French (FR)** region, this plugin implements **efsta EFR** integration within **Syrve POS**.

Integration adds ability to print receipts according to french legislation, add and configure cash registar in Syrve office.

### **Technical documentation**

The following official resources from **efsta** must be reviewed before installation begins. These materials is essential for maintaining knowledge with regional fiscal regulations:

<div data-node="hintBlock" data-color="blue">

Manual for the initial settings of the efsta EFR and further communication with service;

</div>

<div data-node="hintBlock" data-color="blue">

Advanced technical specification;

</div>

<div data-node="hintBlock" data-color="blue">

efsta EFR interface navigation guide;

</div>

<div data-node="hintBlock" data-color="blue">

efsta EFR workflow architecture;

</div>

### **EFR configuration**

1. Download the [efsta EFR ](https://public.efsta.net/EFR/#/FR/);
    - Run the **EFR_FR_**\*.msi\*\* file; Installation is automated, accept all the licensing requirements;
2. Enter the `http://localhost:5618/` adress into browser;
3. Proceed to **Profil** tab; Fill the **Badge** and **TaxId** fields;

<img src="https://files.pyrus.com/services/kb?Id=9a25f7d8-d929-42c6-94fd-00f319ad1a44" alt="image.png" width="1329" height="627">

<div data-node="hintBlock" data-color="red">

❗Badge, TaxId value is obtainable exclusively from the equipment vendor or the tax office.

</div>

In case credentials are correct, the <mark data-color="green">online</mark> status must appear within **Protocole** tab;

<img src="https://files.pyrus.com/services/kb?Id=5184ac64-c687-45b1-9ee6-5d305c3a81bb" alt="image.png" width="1332" height="875">

### **Plugin installation**

1. Shutdown SyrvePOS;
2. Download archive via [link](https://downloads.syrve.online/plugins/Resto%20EfstaFr/);
3. Head to **..\\Front\\Plugins** directory and create *Resto.Front.Api.efstaFr* folder;
4. Unzip archive to created folder;
5. Do not edit the .config file;
6. Run **SyrvePOS**; Once plugin loaded - it'll create the **EFSTA [FR]** entity on the server;

### **Setting up the Syrve Office equipment**

Navigate to **Administration>Equipment settings>Add>Cash register, receipt printer**

- Select **EFSTA [FR]**

<img src="https://files.pyrus.com/services/kb?Id=fd5d9ca5-8c8f-49bb-a864-538cf8e82484" alt="image.png" width="445" height="645">

- Go to **Advanced settings** tab and configure cash registar:

<img src="https://files.pyrus.com/services/kb?Id=ac184289-5745-4437-9944-7c284fb17a8a" alt="image.png" width="439" height="609">

| **Port** | Enter the designated communication port. By default it's **5618**; |
| --- | --- |
| **Host** | Specify the IP address or network path of the remote EFR server; Or localhost if EFR installed locally on computer; |

<div data-node="hintBlock" data-color="red">

❗Verify that the port are opened on the remote computer, in case EFR is installed on the remote device. This is necessary to allow SyrvePOS to establish connection with the EFR service.

</div>

| **SIRET** | Enter SIRET number of the establishment; Value must be entered to print it on the fiscal receipt; |
| --- | --- |

SIRET could be obtainable on the **Données de base** tab(it appears after efsta plugin lauch):

<img src="https://files.pyrus.com/services/kb?Id=0d695051-fdd3-43d9-be16-4c68d0873433" alt="image.png" width="1331" height="803">

<div data-node="hintBlock" data-color="red">

❗Set up your payment types, registers, and tax categories to match the Efsta EFR settings.

After setup, check that all items, modifiers, and products in the price list have a tax rate. Efsta EFR requires this to process and finish any order.

</div>

- Select a printer in Group Settings to enable **fiscal** receipt printing:

<img src="https://files.pyrus.com/services/kb?Id=03ac0c70-f593-4859-a22b-1b333a8d650b" alt="image.png" width="709" height="271">

### **Features of work**

#### **Print receipt popup**

After closing order the pop-up message will appear:

<img src="https://files.pyrus.com/services/kb?Id=2464208d-0b49-4fc9-9cdf-51bfcb8197ad" alt="image.png" width="1516" height="1024">

To disable it and make print receipt by default, the **Print receipt popup** checkbox must be deselected;

<img src="https://files.pyrus.com/services/kb?Id=0c1b5720-1fb7-4522-b9a8-04ed8b598074" alt="image.png" width="437" height="153">

#### **Certification details**

Once the plugin is running, look for a new button in the **Plugins** window. It opens a window with Efsta version details and the certificate number;

Example of window:

<img src="https://files.pyrus.com/services/kb?Id=4e75089c-6daa-4afb-ac0f-821ffa7da6ed" alt="image.png" width="1516" height="1024">

#### **Document reprint**

To reprint a receipt, use the control buttons on the closed order screen;

<img src="https://files.pyrus.com/services/kb?Id=14115638-c3cf-4e86-91cb-fc43db486817" alt="image.png" width="1516" height="1024">

#### **Container**

Accordingly law, customers may return containers and receive a refund.

To use this feature, you will need to configure the dish in Syrve Office.

<img src="https://files.pyrus.com/services/kb?Id=fbf02933-59ee-485b-ae75-42eeeee94695" alt="image.png" width="1213" height="867">

As a result, the receipt will show an item with a negative value when added.

### **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

💡'Unable to connect to the remote server'

</div>

<img src="https://files.pyrus.com/services/kb?Id=63b5f7b1-c45a-4d80-b40c-341dceab1e3e" alt="image.png" width="1920" height="1080">

Possible causes:

- EFR service is stopped;
- If remote EFR server is running - it may be inaccessible;
- Invalid **Host** and **Port** credentials are entered;

<div data-node="hintBlock" data-color="gray">

💡Shift is open over 24 hours

</div>

<img src="https://files.pyrus.com/services/kb?Id=b336cb25-66b0-4fc4-aab4-9c1120b88450" alt="image.png" width="1516" height="1024">

Simply close and reopen till shift. In case it cannot be done, use the Emergency till shift closing;

### **Changelog**

<div data-node="hintBlock" data-color="gray">

V9 build 8.9.14 **[08 May 2026]**

</div>

- **[New feature | SOP-1064]** Change the logic for printing receipt copies;

<div data-node="hintBlock" data-color="gray">

V9 build 8.9.11 **[07 May 2026]**

</div>

- **[New feature | SOP-1056]** Improve the display of information on the fiscal receipt;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 8.9.7 **[28 Apr 2026]**

</div>

- **[New feature | SOP-992]** Fix a bug with passing date and time in the audit block;

<div data-node="hintBlock" data-color="gray">

V9 Preview6 build 8.9.6 **[16 Apr 2026]**

</div>

- **[New feature | SOP-1030]** Implemented the container sale functionality;

<div data-node="hintBlock" data-color="gray">

V9 Preview4 build 8.9.4  V9 Preview6 build 8.9.5 **[12 Mar 2026]**

</div>

- **[New feature | SOP-782]** Enhanced the audit request handling to prevent errors that don't allow to close till shift;

<div data-node="hintBlock" data-color="gray">

V9 Preview4 build 8.9.3 **[12 Feb 2026]**

</div>

- **[Bugfix | SOP-932]** Resolved a bug that caused partial refunds to refund the full order amount;

<div data-node="hintBlock" data-color="gray">

V9 Preview4 build 8.9.1 **[4 Feb 2026]**

</div>

- **[Imporvement | SOP-719]** Refactoring of the **efstaFR** plugin was made;



