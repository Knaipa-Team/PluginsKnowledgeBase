# Resto.Front.Api.PolcardECRPaymentPluginPL

1. [Requirements](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=2-description)
3. [Installation](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=3-installation)
4. [Features of work](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=4-features-of-work)
5. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=5-common-issues-and-troubleshooting)
6. [Changelog](https://pyrus.com/t#kb/article/GPAIThGvVUz?h=6-changelog)

### Requirements

To install the plugin, Syrve version 8.7 or higher are required.

### Description

Plugin developed for Poland region.\
Integration allows connect bank terminals via Polcard protocol to Syrve POS.

Plugin adds ability to create external payment method in Syrve Office with Polcard payment system. Integrational payment method allows SyrvePOS send bank details to print in a fiscal cheque, accordingly to Poland laws.

### Installation

Download [Resto.Front.Api.PolcardECRPaymentPluginPL](https://downloads.syrve.online/plugins/Resto%20PolcardECRPayment/) plugin.

Create a directory Resto.Front.Api.PolcardECRPaymentPluginPL in the folder Syrve POS\\Plugins. Transfer all archive files to a folder.

After installing the plugin, you will also need to enter the terminal's IP address in the plugin's configuration file. Enter it in the “TerminalIP” field.

You will also see the “Port” setting in the configuration file you will also need to enter the terminal's Port.

Also - you need to enter currency code in the config file. For Poland - 985 is сurrency сode.

### Features of work

The integration supports all payment system functions required by Polish law, as well as the reversal feature. Also, please note that after installing the plugin on the front end, you will see a “CheckConnection” button, which is used to verify the connection between the terminal and Syrve POS.

### Common issues and troubleshooting

Currently, the printing of X reports and payments that include tips is not working. This feature is unavailable due to issues on Polcard's end. As soon as Polcard resolves the issue on their end, the feature will be available again.

### Changelog



