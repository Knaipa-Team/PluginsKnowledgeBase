# Resto.Front.Api.BanquetInvoicesPrinting

1. [Requirements](https://pyrus.com/t#kb/article/JlxfvjGJqy6?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/documentation-template-JlxfvjGJqy6?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapibanquetinvoicesprinting-JlxfvjGJqy6?h=3-installation)
4. [Setting up config file](https://pyrus.com/t#kb/article/restofrontapibanquetinvoicesprinting-JlxfvjGJqy6?h=4-setting-up-config-file)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapibanquetinvoicesprinting-JlxfvjGJqy6?h=4-features-of-work)
6. [Changelog](https://pyrus.com/t#kb/article/restofrontapibanquetinvoicesprinting-JlxfvjGJqy6?h=5-changelog)

### Requirements

To install the plugin, Syrve version 9.4 or higher is required.

### Description

The plugin is designed to create prepayment non-fiscal invoices for banquets in Poland, using a pre-made A4 template

### Installation

Download [Resto.Front.Api.BanquetInvoicesPrinting](https://downloads.syrve.online/plugins/Resto%20BanquetInvoicesPrinting/) plugin.

Create a directory Resto.Front.Api.BanquetInvoicesPrinting in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

### Setting up config file

Below are the fields in the configuration file that need to be filled in.

```
<setting name="SaveDocumentLocation" serializeAs="String">
                <value></value>
            </setting>
            <setting name="PaymentPeriodInDays" serializeAs="String">
                <value></value>
            </setting>
            <setting name="IBAN" serializeAs="String">
                <value></value>
            </setting>
            <setting name="SwiftBic" serializeAs="String">
                <value></value>
            </setting>
            <setting name="SettlementAccount" serializeAs="String">
                <value></value>
            </setting>
            <setting name="BankName" serializeAs="String">
                <value></value>
            </setting>
```

SaveDocumentLocation - In this field, you must enter the path where PDF invoice files will be saved on your computer.

PaymentPeriodInDays - this setting duplicates the same setting in the fiscal registrar settings. It indicates the period that will be printed on the invoice, during which this invoice must be paid.

IBAN, SwiftBic, SettlementAccount, BankName - fields in which you must enter information about the restaurant's legal entity. Before entering this information, be sure to consult with the establishment's accountant.

### Features of work

1. After installing the plugin, you will see two new buttons on the banquet order editing screen.
2. The “Pro forma invoice” button will only become active after you click the “EINVOICE” button and enter the legal entity details. The details are entered in the same way as for a regular invoice payment in Poland.

<img src="https://files.pyrus.com/services/kb?Id=eef3be90-763c-47bd-b1c7-1ed8871f0ff8" alt="image.png" width="1907" height="1079">

3. To create an invoice for partial prepayment, you must first make a prepayment in the usual way, then click on the “Pro forma invoice” button. This will generate a PDF invoice file. The file is created based on a pre-created and encoded template, with the information you entered in the guest information entry window (“EINVOICE”), as well as the information you entered in the plugin configuration file during the plugin setup stage.
4. If you click on the “Pro forma invoice” button without entering guest details, nothing will happen and the button will remain inactive.
5. If you click on the “Pro forma invoice” button without making a prepayment but entering guest details, a non-fiscal invoice will be created based on the template for the full amount of the banquet order.
6. After the banquet, you can print a fiscal invoice in the standard way, through the order payment window.

### Changelog



