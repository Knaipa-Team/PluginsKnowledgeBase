# Sale of containers in Poland

The sale of containers in Poland is carried out using [Novitus](../../../%F0%9F%93%A0%20Fiscal%20plugins/Resto.Front.Api.NovitusCashRegisterPlugin/article.md), [Elzab](../../../%F0%9F%93%A0%20Fiscal%20plugins/Resto.Front.Api.ElzabCashRegisterPlugin/article.md), and [Posnet](../../../%F0%9F%93%A0%20Fiscal%20plugins/Resto.Front.Api.PosnetFiscalRegister/article.md) fiscal registers. Syrve version 9.4 or higher is also required. The fiscal

register settings will always be the same for Novitus, Elzab, and Posnet.

1. Install the latest version of the plugin for the corresponding fiscal register.
2. Create new equipment in Syrve Office. Note the new checkbox that has appeared on the additional settings page. You need to check it if you want a reminder and confirmation for the cashier about the need to check the packaging before purchase.

![image.png](attachments/388099f1-a9ba-4a9d-b066-a43f5a794104_image.png){ width="441" }

Additional container configuration is also required in Syrve Office.

Containers for sale are configured as a mandatory group of modifiers on a dish with a minimum quantity of 1, as shown in the screenshot below.

![image.png](attachments/faf494dc-20be-4a07-ac3f-d260adf5527e_image.png)

According to the technical specifications, all packaging must be set up with a 0% tax rate.

The purchase container is configured as a separate product in Syrve Office. Please note the highlighted field, which must be filled in as shown in the screenshot below.

![image.png](attachments/b0022134-1b65-4cb0-a0ed-a95be016c322_image.png)

Also, be sure to pay attention to the additional information tab in the product creation window. You must check the Purchase products at POS box, as this is a key part of the container purchasing methods. I also recommend creating a special supplier from whom all container purchases for the establishment will be made. The last point is optional and requires approval and review by the establishment's accountant.

![image.png](attachments/0a68527a-c34c-4817-88ac-85d9593e6d4f_image.png)

### Changelog

09.01.2026

Changes have been made to the Novitus and Posnet fiscal plugins.

1. Packaging sold is now printed separately on the fiscal receipt, without indicating taxes.

2. When purchasing packaging, in addition to the receipt for the purchase of packaging, a receipt is now printed for the withdrawal of the corresponding purchase amount from the cash register.

As a result of these changes, it has become necessary to additionally configure container items. It is now mandatory to configure user properties for the container items that the establishment sells (those containers that are entered as modifiers).

The settings must be made in strict accordance with the screenshots:

1. Create a custom tag named ‘container’.

![image.png](attachments/80811f95-18c4-4762-8a6c-43e3bffe26da_image.png)

2. Assign this tag to all items of container sold.

![image.png](attachments/4362539d-aea6-4073-82db-25e0c75799fa_image.png)





