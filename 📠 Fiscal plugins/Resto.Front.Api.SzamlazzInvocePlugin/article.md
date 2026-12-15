# Resto.Front.Api.SzamlazzInvocePlugin

### `Front.API` `HU`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=2-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=3-description)
3. [Technical documentation](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=4-technical-documentation)
4. [Installation](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=5-installation)
5. [Configuration](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=6-configuration)
6. [Features of work](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=11-features-of-work)
7. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=17-common-issues-and-troubleshooting)
8. [Changelog](https://pyrus.com/t#kb/article/restofrontapiszamlazzinvoceplugin-BabrmJkek04?h=19-changelog)

---

## **Requirements**

- Syrve POS (Syrve Front) 9.5 and higher
- .NET Framework 4.7.2 or later
- A terminal group **with a main terminal** (without it the plugin does not start)
- Active internet connection on the main terminal (access to `www.szamlazz.hu`)
- Számlázz.hu account with Számla Agent access and an **Agent key**

---

## **Description**

This plugin connects Syrve POS with the Hungarian invoicing service **Számlázz.hu**. When the cashier closes an order, the plugin sends it to Számlázz.hu and an invoice (számla) is issued automatically.

An invoice is issued **only for an order that has buyer details**. The cashier enters them in the **"Számlázási adatok"** window before payment. An order without buyer details is not touched: the fiscal cheque is printed as usual.

| **At the SyrvePOS** | **In Számlázz.hu** |
| --- | --- |
| Sale | Invoice (`számla`) |
| Prepayment (advance) | Prepayment invoice (`előlegszámla`) |
| Closing an order that has a prepayment | Final invoice (`végszámla`) |
| Full return | Reversal invoice (`sztornó számla`) |
| Cancelling a prepayment | Reversal of the prepayment invoice |
| Product return | Corrective invoice (`helyesbítő számla`) |

The invoice is issued **after** the order is closed. If any issue occured - cashier gets a message and the document can be sent again from the status window.

The texts the cashier sees are in Hungarian.

---

## **Technical documentation**

<div data-node="hintBlock" data-color="blue">

**Számla Agent documentation**

</div>

 https://docs.szamlazz.hu/agent/

---

## **Installation**

**Step 1: Prepare the Számlázz.hu account**

1. Log in to your Számlázz.hu account and get the **Agent key** (`Számla Agent kulcs`). Keep it private — you will enter it in Step 1 of the Configuration.\

2. Turn on the account setting **"Rendelésszám ismétlődés tiltása"** (no repeated order numbers). Syrve sometimes duplicates orders; with this setting Számlázz.hu returns the invoice that already exists instead of creating a second one.\

3.  Create an invoice pad (`számlatömb`) in the account. See `InvoiceNumberPrefix` in the Configuration. <mark data-color="blue">*(Only if you need your own invoice number prefix)*</mark>\

4. E-invoicing must be enabled on the Számlázz.hu portal first. *<mark data-color="blue">(Only if you use e-invoices)* </mark>

**Step 2: Copy the plugin files**

Do this on **every terminal** of the group (the main terminal and the cashier terminals).\


1. Close Syrve POS completely
2. Download archieve from public repository.
3. Copy the plugin files into:\
`[Syrve Installation Path]\Plugins\Resto.Front.Api.SzamlazzInvocePlugin\`
4. Do **not** open Syrve POS yet — configure the plugin first.

---

## **Configuration**

### **Minimum setup**

Three things must be set for the plugin to work: 

1. **the Agent key**
2. **VAT mapping**
3. **payment type mapping**. 

Everything else has a working default.

<div data-node="hintBlock" data-color="blue">

**Step 1: Create the terminal config and enter the Agent key**

</div>

***Main terminal only**.* Cashier terminals do not need the key, just the plugin on-board.

1. Seek for `Resto.Front.Api.SzamlazzInvocePlugin.dll.config` in the plugin folder;
2. Open in a text editor and put the key **as plain text** into `AgentKey`:

```xml
<setting name="AgentKey" serializeAs="String">
  <value>YOUR-AGENT-KEY</value>
</setting>
```

1. Save the file.

On the first start the plugin **encrypts the key** and rewrites it as `dpapi:...`

<div data-node="hintBlock" data-color="red">

**❗An encrypted key works only on the computer where it was encrypted.** If you copy the config to another computer, the plugin stops there. Enter the key again as plain text.

</div>

**Step 2: Map Syrve tax categories to VAT codes (`Vats`)**

Each line has the form `<tax category name in Syrve> - <VAT code in Számlázz.hu>`:

```xml
<setting name="Vats" serializeAs="Xml">
  <value>
    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <string>27%-27</string>
      <string>18%-18</string>
      <string>5%-5</string>
      <string>No Vat-TAM</string>
    </ArrayOfString>
  </value>
</setting>
```

- The name on the left must be **exactly** the tax category name used in Syrve (case-sensitive).
- For a category **without VAT** use `TAM`.
- A product whose category is not listed gets the `DefaultVat` code (default `27`).

**Step 3: Map Syrve payment types to Számlázz.hu payment methods (`PaymentTypes`)**

Each line has the form `<payment type name in Syrve> - <payment method in Számlázz.hu>`:

```xml
<setting name="PaymentTypes" serializeAs="Xml">
  <value>
    <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <string>Cash - Készpénz</string>
      <string>Card - Bankkártya</string>
	  <string>Cashless - Átutalás</string>
    </ArrayOfString>
  </value>
</setting>
```

- The Számlázz.hu payment method is one of: `Készpénz` (cash), `Bankkártya` (card), `Átutalás` (bank transfer), `Csekk` (cheque).
- **Every** payment type that can be used on orders with buyer details must be in the list.

**Then Syrve POS might be started**.

### **Where to get config values**

| **Setting** | **Where to get it** |
| --- | --- |
| **AgentKey** | Your **Számlázz.hu account** — the Agent key (`Számla Agent kulcs`) |
| **Vats** (left side) | Tax category names as they are set up in **Syrve Office** and assigned to products |
| **Vats** (right side) | VAT code accepted by Számlázz.hu: a percentage such as `27`, `18`, `5`, or `TAM` |
| **PaymentTypes** (left side) | Payment type names as they are set up in **Syrve Office** |
| **PaymentTypes** (right side) | One of `Készpénz`, `Bankkártya`, `Átutalás`, <br>`Csekk` |
| **InvoiceNumberPrefix** | The prefix of an invoice pad (`számlatömb`) in your **Számlázz.hu account** |
| **Bank**, **BankAccount** | Your own bank details, if they should be printed on the invoice |

### **Check that the plugin started**

1. Open the Syrve log folder `%APPDATA%\Syrve\CashServer\Logs`
2. Find the latest log and search for **`Current settings`** — the plugin writes all effective settings there (the Agent key is hidden as `***`)
3. On the cashier terminal, the **"Számlázási adatok"** button appears on the order screen and the **"Számlázz"** item appears in the Plugins menu

If Syrve shows a red message at start, see Troubleshooting chapter.

### **All settings explained**

| **Setting** | **Default** | **Description** |
| --- | --- | --- |
| **AgentKey** | Empty | **Required** on the main terminal. Számla Agent key |
| **Url** | `https://www.szamlazz.hu/szamla/` | Számla Agent address. <br>Do not change |
| **Vats** | `27%-27`, `18%-18`, `5%-5`, `No Vat-TAM` | **Adjust to your site.** <br>Tax category - VAT code |
| **PaymentTypes** | `Cash - Készpénz` | **Adjust to your site.** Payment type - payment method |
| **DefaultVat** | `27` | VAT code for a product whose tax category is not in `Vats` |
| **PrepaymentVat** | `27` | VAT code of prepayment invoice lines. |
| **ElectronicInvoice** | `False` | `True` = e-invoice enabled. <br>Must be enabled in the Számlázz.hu account first |
| **InvoiceLang** | `hu` | Invoice language: `hu`, `en`, `de`, ... |
| **InvoiceNumberPrefix** | Empty | Invoice number prefix = an invoice pad in your account.<br><br>Empty = the default pad. **Case-sensitive.** |
| **Bank**, **BankAccount** | Empty | Seller bank and account on the invoice (optional) |
| **SavePdf** | `True` | Download the invoice PDF and save it on the main terminal |
| **PdfFolder** | Empty | Folder for PDFs. <br>Empty or a relative path = inside the Syrve data folder (`...\Invoices`). <br><br>An absolute path is used as is |
| **InvoiceRetentionDays** | `31` | How many days the document journal is kept. `0` = never clean up. Allowed range: 0–3650 |

If any setting is invalid, the plugin does not start and the red message names the setting.

After any change in the config, **completely close Syrve POS** and start it again.

---

## **Features of work**

<div data-node="hintBlock" data-color="blue">

### **Buyer details ("Számlázási adatok")**

</div>

The button is on the **order screen** and on the **payment screen**:

<img src="https://files.pyrus.com/services/kb?Id=ed199c35-baeb-4e08-b07d-9ccac4c1cf22" alt="image.png" width="1920" height="1080">

| **Field** | **Notes** |
| --- | --- |
| **Vevő típusa** (buyer type) | Hungarian company with tax number (default), EU company, non-EU company, or buyer without tax number (private person) |
| **Név, Irányítószám, Település, Cím** | Name, zip, city, address — required |
| **Ország** | Country, `HU` by default |
| **Adószám** | Hungarian tax number, <br>format `12345676-1-12`<br>*(required for a Hungarian company)* |
| **Közösségi adószám** | EU tax number, for example `DE123456789` *(required for an EU company)* |
| **E-mail**, **Számla küldése e-mailben** | E-mail is required only if the invoice is sent by e-mail |

- **"Ellenőrzés"** checks the Hungarian tax number with NAV and fills in the buyer name and address (the address comes as one line).
- **"Mentés"** saves the details. 
- **"Törlés"** removes them (the order will be closed without an invoice). 
- **"Mégse"** closes the window without changes.
- The details are removed after a sale or a final invoice. After a prepayment they stay until the order is closed.

<div data-node="hintBlock" data-color="blue">

### **Invoice on closing the order**

</div>

- The invoice is issued by itself when order closed. The cashier sees a message **only if something is wrong**.
- Only the **main terminal** talks to Számlázz.hu. Cashier terminals pass their requests to it through SyrvePOS, so the main terminal must be on.

<div data-node="hintBlock" data-color="blue">

### **Prepayment and final invoice**

</div>

- A prepayment creates a prepayment invoice. When the order is closed, the final invoice contains the lines of the closing cheque and the prepayment deducted as a "+" / "−" pair.
- The deduction lines are always named **"Előleg"**, whatever the invoice language is.

<div data-node="hintBlock" data-color="blue">

### **Status window ("Számlázz")**

</div>

Open it from the **Plugins** menu on any terminal.

<img src="https://files.pyrus.com/services/kb?Id=0e88da85-dba3-477a-b830-5d8c639402f8" alt="image.png" width="1920" height="1080">



- Shows the documents of a chosen period; search by invoice number, order number or buyer.
- Shows the details of a document: lines sent, buyer, payment method, errors, PDF.
- **"Újraküldés"** sends a failed document again. At most 5 attempts per document; one attempt can take up to 1.5 minutes.

<div data-node="hintBlock" data-color="blue">

### **PDF and journal**

</div>

- The PDF of each invoice is saved on the **main terminal**, in `PdfFolder`, named after the invoice number.
- The plugin **does not print** the PDF or send it to the buyer. Printing and handing it over is up to the restaurant.
- The plugin **never deletes** PDF files. They are your archive.
- No PDF is saved when `SavePdf = False`, or for a document that was found in Számlázz.hu during a retry. You can download these copies, and old invoices, from your Számlázz.hu account.
- Once a day the main terminal cleans the journal: finished orders older than `InvoiceRetentionDays` are removed, together with old buyer details. Documents with an error or without an answer are never removed.

---

## **Common issues and troubleshooting**

### **Limitations**

- **Mixed payment is not supported.** A cheque of an order with buyer details that is paid by several payment types, or by a type missing from `PaymentTypes`, is stopped **before it is printed**. The cashier changes the payment or presses **"Törlés"**.
- **One prepayment per order.** A second prepayment cheque of an order with buyer details is stopped before it is printed. This also applies after a cancelled prepayment: delete such an order and enter it again.
- **No final invoice while the prepayment is unfinished.** Finish the prepayment in the status window; the final invoice of that order is then made by hand in Számlázz.hu.
- **Full return of an order with a prepayment and a final invoice** reverses only the final invoice. If needed, reverse the prepayment invoice by hand in Számlázz.hu.
- **Product returns:** Syrve splits returned lines by unit, so the net and VAT of the invoice remainder can be 1 Ft off per VAT rate (the gross amount is correct).
- **A plain cheque was already printed (no buyer details).** Cancel the order and close it again with buyer details. Closing the same order a second time does not create a new invoice, because the document ID is built from the order ID. The cashier gets a message and has to enter the order again.
- Values of `fizmod` in `PaymentTypes` and VAT codes in `Vats` are **not checked** by the plugin. A typo shows up as a Számlázz.hu error when an invoice is issued.
- **HUF only.**

<div data-node="hintBlock" data-color="gray">

**💡 Red message at start: "A Számlázz bővítmény beállításai hibásak..."**

</div>

**Causes:**

- A setting in the config has a wrong value (for example an invalid `PdfFolder` path, `InvoiceRetentionDays` out of range, a `Vats` / `PaymentTypes` line without `-`, or a repeated name)
- `AgentKey` is empty on the main terminal

**What could be done:**

1. Read the message: it names the bad setting
2. Fix it in the **terminal config** (remember it overrides the plugin config)
3. Completely close Syrve POS and start it again
4. Search the log for `Current settings` to see what the plugin actually uses

---

<div data-node="hintBlock" data-color="gray">

**💡 Message: "Az AgentKey ezen a gépen nem fejthető vissza..."**

</div>

**Causes:**

- The config with the encrypted key (`dpapi:...`) was copied from another computer

**What could be done:**

1. Open the terminal config (the exact path is in the log, line `AgentKey in the config files`)
2. Replace the `dpapi:...` value with the Agent key as plain text
3. Restart Syrve POS — the plugin encrypts it again

---

<div data-node="hintBlock" data-color="gray">

**💡 Message: "A terminálcsoportnak nincs fő terminálja..."**

</div>

**Causes:**

- The terminal group has no main terminal

**What could be done:**

1. Set a main terminal for the terminal group
2. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 The "Számlázási adatok" button or the "Számlázz" menu item is missing**

</div>

**Causes:**

- The plugin is not installed on this terminal, or the files are in a wrong folder
- The plugin stopped at start because of a setting error

**What could be done:**

1. Check that the files are in `Plugins\Resto.Front.Api.SzamlazzInvocePlugin\` **on this terminal**
2. Check the log for errors at start
3. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Cheque is not printed: "Vegyes fizetéssel nem készíthető számla" or "A(z) „...” fizetési mód nincs beállítva a számlázáshoz"**

</div>

**Causes:**

- The order has buyer details and is paid with several payment types (not supported)
- The payment type is not listed in `PaymentTypes`, or the name differs (the name is case-sensitive)

**What could be done:**

1. Choose a single payment type, or press **"Törlés"** in the buyer details window to close the order without an invoice
2. Add the missing payment type to `PaymentTypes` on **all terminals**
3. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 The cheque is printed but there is no invoice**

</div>

**Causes:**

- Számlázz.hu is not reachable (internet down, or the service is down)
- Wrong Agent key
- A typo in the payment method (`fizmod`) or the VAT code
- A wrong `InvoiceNumberPrefix` (Agent error 202)

**What could be done:**

1. Open **Plugins → "Számlázz"**, select the document and read the error in the details
2. Fix the cause (internet, key, config)
3. Press **"Újraküldés"** (up to 5 attempts per document)
4. If it still fails, issue the invoice by hand in Számlázz.hu. The cheque itself is valid.

---

<div data-node="hintBlock" data-color="gray">

**💡 Message: "Ehhez a rendeléshez már van számla..."**

</div>

**Causes:**

- The same order was closed again. The plugin builds the document ID from the order ID, so a second invoice for the same order is not created.

**What could be done:**

1. Cancel the order and enter it again as a new order (see *Limitations*)

---

<div data-node="hintBlock" data-color="gray">

**💡 Wrong VAT rate on the invoice**

</div>

**Causes:**

- The tax category name in `Vats` does not match the one in Syrve exactly, so `DefaultVat` was used
- Prepayment lines are always invoiced with `PrepaymentVat` (this is intended)

**What could be done:**

1. Compare the tax category name in Syrve Office with the left side of the `Vats` line (case-sensitive)
2. For items without VAT use `TAM`
3. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Duplicate invoices for one order**

</div>

**Causes:**

- Syrve duplicated the order and **"Rendelésszám ismétlődés tiltása"** is off in Számlázz.hu

**What could be done:**

1. Turn the setting on in your Számlázz.hu account
2. Reverse the duplicate invoice in Számlázz.hu

---

<div data-node="hintBlock" data-color="gray">

**💡 No PDF file**

</div>

**Causes:**

- `SavePdf = False`
- The document was found in Számlázz.hu during a retry (no PDF is downloaded then)
- PDFs are saved on the **main** terminal, not on the cashier terminal where the order was closed

**What could be done:**

1. Check `SavePdf` and `PdfFolder` on the main terminal
2. Download the PDF from your Számlázz.hu account

---

## **Changelog**



