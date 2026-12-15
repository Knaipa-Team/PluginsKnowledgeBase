# Resto.Front.Api.ArgenteaPayment

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiargenteapayment-SPj0lYxyVj8?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiargenteapayment-SPj0lYxyVj8?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapiargenteapayment-SPj0lYxyVj8?h=3-installation)
4. [Features of work](https://pyrus.com/t#kb/article/restofrontapiargenteapayment-SPj0lYxyVj8?h=4-features-of-work)
5. Changelog

### Requirements

To install the plugin, Syrve version 7.6 and higher is required.

### Description

The plugin is designed to interact with the Argentea terminal. A special feature of this plugin is that DS can be returned only for the last transaction. Combined payment possible.

### Installation

Download [Resto.Front.Api.ArgenteaPayment](https://downloads.syrve.online/plugins/Resto%20ArgenteaPayment/) plugin.

Create a directory [Resto.Front.Api.ArgenteaPayment](https://downloads.syrve.online/plugins/Resto%20ArgenteaPayment/) in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

To configure the plugin, open the Resto.Front.Api file. ArgenteaPaymentPlugin.dll.config Edit the following

settings

- DebugMode - Enabling the payment plugin debugging mode (required only during tests or in cases of failure or incorrect operation)
- TerminalIpAddress - Terminal Ip Address
-  ShopCode - Shop ID
- RUPP - Issued by the acquirer
- CashCounter - Cash register number in the store
- ProductNumber - Product number for which the amount will be calculated if the order amount is less than the voucher amount
- CleanDbDays - Data storage period in the database
- ArgenteaDiscount - Name of the discount system according to which the discount on the voucher will be applied
- EnableBeforeDoPrint - Enabling QR code printing for change (discounts)
- EnablePrintQRCode - Print the QR Code

### Features of work

The client pays for the order and wants to redeem part of the order with a voucher. When paying, the plugin is called up and offers a menu with a choice of payment options by card or paper voucher. After the voucher(s) are processed, the plugin recalculates the order amount. If the voucher(s) are not enough, the rest of the order is paid by other payment methods. If the amount of the voucher(s) exceeds the order amount, then the order recalculation algorithm is activated by adding a special product (read below ProductNumber and Setting up a product with an open price (ProductNumber)) and changing the order amount to the amount of the voucher(s) .

It turns out that \[Order Amount\] = \[Product1\]+ \[Product2\]+…+ \[ProductN\] 

\[Order Amount\]\<\[Voucher Amount(s)\]

\[Voucher Amount\]= \[Product1\]+ \[Product2\]+...+ \[ProductN\] + \[ProductNumber = \[Voucher Amount\] - \[Order Amount\]\]

Example order for the amount of 10.50

10.50 = 2.50 + 5.50 + 3.50

Payment by voucher in the amount of 12.00 Recalculated amount 12-10.50=2.50 12.00 = 2.50 + 5.50 + 3.50 + 2.50

When printing checks closing the order, in this case an additional check will also be printed with the specified amount of 2.50, which the client can spend in this establishment for a limited time.

