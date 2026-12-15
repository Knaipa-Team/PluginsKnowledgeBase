# Resto.Front.Api.PiggyPlugin

`Front.API` `On-demand`

1. [Requirements](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=3-installation)
3. [Installation](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=3-installation)
4. [Configuration](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=4-configuration)
5. [Features of work](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=17-features-of-work)
6. [Common issues and troubleshooting](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=25-common-issues-and-troubleshooting)
7. [Changelog](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=26-changelog)

---

## **Requirements**

- Syrve POS (Syrve Front) **8.7.7 and higher** (plugin API version `V8`)
- **On-demand** plugin: it is not tied to any region or country
- License for the plugin is issued **on the server**
- Active internet connection on every terminal (access to `https://api.piggy.eu`)
- An account on **business.leat.com** with the Syrve integration available (needed to get the token)

---

## **Description**

This plugin connects Syrve POS with the loyalty platform **Piggy / Leat** (`business.leat.com`). The cashier identifies the guest in the order, and then can:

- earn points,
- top up the guest's prepaid card,
- spend points on rewards,
- redeem vouchers,
- and the guest's **tier discount** is applied automatically.

A new **Leat** button appears on the order screen. Everything is done from it.

| **What the cashier does** | **What happens** |
| --- | --- |
| Identifies the guest (email or card) | The guest card opens with status, tier and balances |
| **Earn** | Points for gift spending are earned by the rules set in Leat |
| **Top Up Prepaid Card** | A prepaid item is added to the order; after the order is closed the sum goes to the guest's prepaid balance |
| **List rewards** | Guest spends points; the reward is applied as a gift, a fixed amount or a percentage discount |
| **Add voucher** | Voucher code is redeemed as a gift or as a fixed amount |
| **Check-out** | Guest is logged out from the order |
| Opens the Payment screen | Tier discount (and gift card, if used) is applied automatically |

<div data-node="hintBlock" data-color="blue">

**Naming:** the plugin and the API are called **Piggy**, the web platform and the button in Syrve are called **Leat**. It is the same service.

</div>

---

## **Installation**

**Step 1: Copy the plugin files**

Do this on **every terminal** of the group: the main terminal and the secondary terminals (the ones that connect to the main terminal).

<div data-node="hintBlock" data-color="blue">

**Main and secondary terminals**

- **Main terminal:** the plugin must be installed **and configured** (Configuration chapter). Orders can be closed only on the main terminal.
- **Secondary terminal:** it is enough to **install the plugin files**. The config can stay empty, no token is needed.
- If the restaurant has **two main terminals**, each of them is configured separately, with its own register and token.

</div>

1. Close Syrve POS completely
2. Download the archive: [Resto.Front.Api.PiggyPlugin](https://downloads.syrve.online/plugins/Resto.Front.Api.PiggyPlugin/)
3. Copy the plugin files into:\
`[Syrve Installation Path]\Plugins\Resto.Front.Api.PiggyPlugin\`
4. Do **not** open Syrve POS yet. Configure the plugin first.

Files in the archive:

| **File** | **Purpose** |
| --- | --- |
| `Resto.Front.Api.PiggyPlugin.dll` | The plugin |
| `Resto.Front.Api.PiggyPlugin.dll.config` | **Settings of the plugin. This is the file you edit** |
| `manifest.xml` | Plugin description for Syrve. Do not edit |
| other `.dll` files | Libraries the plugin needs. Do not edit |

**Step 2: Prepare Leat and Syrve Office**

The plugin works only if these things already exist. Each one is described in the [Configuration](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=4-configuration) chapter:

- [ ]  Token from business.leat.com
- [ ]  Discounts in Syrve Office (one per tier + one open-price discount)
- [ ]  Prepaid product in Syrve Office
- [ ]  Two payment types in Syrve Office (`Piggy Gift Card`, `Piggy Prepaid`)
- [ ]  Custom attributes in business.leat.com (for vouchers and rewards)

---

## **Configuration**

### **Minimum setup**

Only **the token** is strictly required to start the plugin. The rest is needed for the features:

| **You want to use** | **You must set** |
| --- | --- |
| Guest identification | `server`, `token` |
| Tier discounts | `discounts` + discounts in Syrve Office |
| Top Up Prepaid Card | `prepaid_article` + product and payment type in Syrve Office |
| Vouchers | `voucher_sku_key`, `voucher_amount_key` + attributes in Leat |
| Rewards as gift / amount / discount | `rewards_sku_key`, `rewards_amount_key`, `reward_percent_key`, `discount_type` + attributes in Leat + discount in Syrve Office |

### **The config file**

*Main terminal only.* Secondary terminals do not need any settings.

Settings are stored in `Resto.Front.Api.PiggyPlugin.dll.config` in the plugin folder. Open it in a text editor. Every setting looks like this:

```xml
<setting name="server" serializeAs="String">
    <value>https://api.piggy.eu</value>
</setting>
```

After any change in the config, **completely close Syrve POS** and start it again.

### **All settings explained**

| **Setting** | **Example value** | **Description** |
| --- | --- | --- |
| **server** | `https://api.piggy.eu` | Address of the Piggy API. Do not change |
| **token** | `YOUR-TOKEN` | **Required.** Access token of the terminal. See Step 1 |
| **contact_identifier_name** | `Loyalty Card` | The name Syrve uses for the Leat contact identifier when a guest is registered or identified. `Loyalty Card` is the default. Leave as is |
| **discounts** | `951\|DiscountBronze` | Matches a guest tier with a discount from Syrve Office. One line per tier. See Step 2 |
| **prepaid_article** | `00019` | SKU of the product for **Top Up Prepaid Card**. See Step 3 |
| **voucher_sku_key** | `syrve_sku` | Internal name of the Leat attribute with the SKU of the voucher gift. See Step 5 |
| **voucher_amount_key** | `syrve_amount` | Internal name of the Leat attribute with the voucher amount. See Step 5 |
| **rewards_sku_key** | `rewards_sku` | Internal name of the Leat attribute with the SKU of the reward gift. See Step 6 |
| **rewards_amount_key** | `rewards_amount` | Internal name of the Leat attribute with the reward amount. See Step 6 |
| **reward_percent_key** | `reward_percent` | Internal name of the Leat attribute with the reward discount percent. See Step 6 |
| **discount_type** | `PiggyDiscount` | Name of the open-price discount in Syrve Office. Used when a reward is redeemed as a discount. See Step 4 |
| **AllowedDiscountsWhitelist** | empty | Leave empty (default) |

### **Where to get config values**

| **Setting** | **Where to get it** |
| --- | --- |
| **token** | **business.leat.com** → Apps → Integrations → Syrve → Auth → Add register |
| **discounts** (left side) | **business.leat.com** → Loyalty → Tiers → open a tier → number in the URL |
| **discounts** (right side) | Discount name in **Syrve Office** |
| **prepaid_article** | **Syrve Office** → product → Stock list code (SKU) |
| ***_key** settings | **business.leat.com** → Settings → Attributes → *Internal name* column |
| **discount_type** | Discount name in **Syrve Office** |

---

### **Step 1: Get the token**

The token is created in Leat, one per **main terminal**. Secondary terminals do not need a token.

1. Log in to **business.leat.com**
2. Go to **Apps → Integrations → Syrve**
3. Open the **Auth** tab and press **Add register**
4. Fill in the fields: **Name**, **Terminal Id**, **Business profile**
5. Press **Create**
6. **Copy the token and save it somewhere safe immediately**

> <img src="https://files.pyrus.com/services/kb?Id=1a936aa2-1fa3-4660-85e2-a1b5f67feaaf" alt="1_Step123.png" width="1920" height="966">

> <img src="https://files.pyrus.com/services/kb?Id=e4b94c18-588d-4b29-ba13-29d1f7b4a85c" alt="2_Step1234.png" width="1920" height="966">

<div data-node="hintBlock" data-color="red">

**❗The token is shown only once.** If you lose it, you have to create a new register.

</div>

**Where to get the Terminal Id**

The **Terminal Id** is the GUID of the Syrve terminal. There are two ways to get it:

- **From the log of the terminal (easiest).** Open the folder \
`%APPDATA%\Syrve\CashServer\Logs`, open `cash-server.log` and search for\
`RegisterTerminal`. The line looks like this, and the Terminal Id is the value of `TerminalId`:

```
INFO [47] [TerminalRegistrator:RegisterTerminal] - Trying to register terminal (or checking terminal registration) with parameters [ServerUrl='https://serveraddress.syrve.online/resto' TerminalId='00000000-aaaa-bbbb-cccc-000000000000' TerminalName='' ...
```

- **From the public Syrve Transport API** (the list of terminals of the organization).

<div data-node="hintBlock" data-color="blue">

Use the Terminal Id of the terminal where the plugin is installed. Do not mix up terminals when there are several.

</div>

If the restaurant has two main terminals, create a separate register (with its own Terminal Id) and get a separate token for each of them.

Put the token into the config:

```xml
<setting name="token" serializeAs="String">
    <value>YOUR|TOKEN</value>
</setting>
```

---

### **Step 2: Tier discounts** 

*(discounts)*

Each guest tier in Leat gets its own discount in Syrve Office. When the guest is identified, the plugin applies the discount of the guest's tier automatically.

**2.1. Find the tier ID in Leat**

1. Go to **Loyalty → Tiers**
2. Open any tier
3. Look at the browser address. The number right before `/information` is the **tier ID**

> <img src="https://files.pyrus.com/services/kb?Id=11a93a65-8e4f-4691-8704-81ed4c855b29" alt="howtogettierid.png" width="1920" height="1032">

**2.2. Create a discount for the tier in Syrve Office**

Create one discount per tier. The percentage can be any you want.

1. **Name** and **Name on guest bill**: for example `DiscountBronze`. Discount type:\
 `Discounts & Surcharges`

> <img src="https://files.pyrus.com/services/kb?Id=edfe7a94-685b-4d21-aff0-8f3a7ff07ac9" alt="TierDiscountTemplate_page1.png" width="471" height="736">

1. Leave **Can be set manually**, **Can be set by card** and **Set automatically** unchecked. Select all places of sale and all service modes. Keep **Can be used with other discounts** checked

> <img src="https://files.pyrus.com/services/kb?Id=dc46c415-ddca-425d-ada5-aca3af921e16" alt="TierDiscountTemplate_page2.png" width="471" height="736">

1. Choose **Discount → Percentage** and enter the percent for this tier

> <img src="https://files.pyrus.com/services/kb?Id=687ea250-d0b3-4e83-9187-5a243435b29e" alt="TierDiscountTemplate_page3.png" width="471" height="736">

**2.3. Add a line for every tier to the config**

Format of each line: `<tier ID>|<discount name in Syrve Office>`

```xml
<setting name="discounts" serializeAs="Xml">
    <value>
        <ArrayOfString xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
            <string>951|DiscountBronze</string>
            <string>950|DiscountSilver</string>
            <string>933|DiscountGold</string>
        </ArrayOfString>
    </value>
</setting>
```

- Add a **new `<string>` line for every tier** you use.
- The name on the right must be **exactly** the discount name in Syrve Office.

---

### **Step 3: Prepaid card top-up**

***(**prepaid_article**)***

**3.1. Create a product in Syrve Office**

- Any name (for example `PrepaidArticle`)
- Fill in the **Stock list code (SKU)**
- Turn on **Open price**
- Include it in the price list for the places of sale

> <img src="https://files.pyrus.com/services/kb?Id=6357508e-6924-40d5-8943-bee0e7868b84" alt="PrepaidProductExample.png" width="1641" height="912">

**3.2. Put the SKU into the config**

```xml
<setting name="prepaid_article" serializeAs="String">
    <value>00019</value>
</setting>
```

The payment type for this feature is created in [Step 7](#step-7-payment-types-in-syrve-office).

---

### **Step 4: Discount for rewards**

***(**discount_type**)***

This discount is used when a guest redeems a reward as a **discount** or as an **amount**. It must be an **open-price** discount, so the plugin can set the value itself.

1. In Syrve Office create a discount, for example `PiggyDiscount`

> <img src="https://files.pyrus.com/services/kb?Id=47ae3b8f-2b26-4025-a91a-74124a03422a" alt="MainDiscountTemplate_page1.png" width="471" height="736">

1. Same settings as for the tier discount: all places of sale, all service modes, can be used with other discounts

> <img src="https://files.pyrus.com/services/kb?Id=894e340b-6524-4e7d-95bc-532f04bc6c5b" alt="MainDiscountTemplate_page2.png" width="471" height="736">

1. Choose **Discount → Fixed amount** and check **Specify amount**. Leave the amount `0.00`

> <img src="https://files.pyrus.com/services/kb?Id=80643b99-66dd-469c-8772-e158ab9f4299" alt="MainDiscountTemplate_page3.png" width="471" height="736">

1. Put the name into the config:

```xml
<setting name="discount_type" serializeAs="String">
    <value>PiggyDiscount</value>
</setting>
```

---

### **Step 5: Voucher attributes**

***(**voucher_sku_key**,** voucher_amount_key**)***

Vouchers need two custom attributes in Leat. They tell the plugin **what** the voucher gives and **how much**.

**5.1. Create the attributes**

1. In Leat press the gear icon → **Attributes**
2. In **The type of attribute** choose **Promotion**
3. Press **Add attribute** and create:

| **Attribute** | **Data type** | **Config setting** |
| --- | --- | --- |
| For example `syrve_sku` | **Text** | `voucher_sku_key` |
| For example `syrve_amount` | **Decimal number** | `voucher_amount_key` |

> <img src="https://files.pyrus.com/services/kb?Id=4281e926-9958-494b-87b8-a7ded4a24a0a" alt="CustomAttributesValue.png" width="1920" height="966">

<div data-node="hintBlock" data-color="blue">

The config needs the **Internal name** of the attribute (second column), not its display name.

</div>

**5.2. Fill the attributes on every voucher**

Open the voucher → **Custom attributes** → **Edit**:

- **SKU attribute**: SKU of the gift card item from Syrve Office
- **Amount attribute**: how much money the voucher gives (when redeemed as gift) or the fixed discount sum (when redeemed as amount)

> <img src="https://files.pyrus.com/services/kb?Id=dcb931a9-01a9-49d3-aeb3-b0d780660451" alt="VoucherCustomAttributesExamples.png" width="1920" height="966">

**5.3. Put the internal names into the config**

```xml
<setting name="voucher_sku_key" serializeAs="String">
    <value>syrve_sku</value>
</setting>
<setting name="voucher_amount_key" serializeAs="String">
    <value>syrve_amount</value>
</setting>
```

---

### **Step 6: Reward attributes**

*(rewards_sku_key, rewards_amount_key, reward_percent_key)*

Rewards work the same way as vouchers, with three attributes.

**6.1. Create the attributes**

1. In Leat press the gear icon → **Attributes**
2. In **The type of attribute** choose **Reward**
3. Press **Add attribute** and create:

| **Attribute** | **Data type** | **Config setting** | **Used when the reward is redeemed as** |
| --- | --- | --- | --- |
| For example <br data-node="hardBreak">`rewards_sku` | **Text** or **Long text** | `rewards_sku_key` | Gift |
| For example <br data-node="hardBreak">`rewards_amount` | **Decimal number** | `rewards_amount_key` | Gift, Amount (fixed sum) |
| For example <br data-node="hardBreak">`reward_percent` | **Decimal number** | `reward_percent_key` | Discount (percent) |

> <img src="https://files.pyrus.com/services/kb?Id=dec453b6-1ae8-492c-9117-f87d08977384" alt="RewardCustomAttributesExamples.png" width="1920" height="966">

**6.2. Fill the attributes on every reward**

Open the reward → **Custom attributes** → **Edit** and enter the values (for example `100` percent, `1` amount, SKU of the item).

> <img src="https://files.pyrus.com/services/kb?Id=896b0bc4-973b-4121-88bc-dadba5dd0143" alt="CustomAttributesValueReward.png" width="1920" height="966">

**6.3. Put the internal names into the config**

```xml
<setting name="rewards_sku_key" serializeAs="String">
    <value>rewards_sku</value>
</setting>
<setting name="rewards_amount_key" serializeAs="String">
    <value>rewards_amount</value>
</setting>
<setting name="reward_percent_key" serializeAs="String">
    <value>reward_percent</value>
</setting>
```

---

### **Step 7: Payment types in Syrve Office**

Create two payment types: one for gift rewards and one for the prepaid card.

1. In Syrve Office go to **Retail Sales → Payment types**
2. Press **Add...**
3. **Name** and **Name on receipt**: `Piggy Gift Card` (second one: `PiggyPrepaid`)
4. **Type**: `External payment type`
5. **Non-cash type**: `Piggy Gift Card` (second one: `Piggy Prepaid`)
6. Leave **Can be combined with other payment types** and **Apply to all item categories** checked
7. Save

> <img src="https://files.pyrus.com/services/kb?Id=a3ac1b97-98fd-4e33-b0bc-90f085407804" alt="PiggyGiftCardPaymentTypeConfiguration.png" width="1250" height="744">

> <img src="https://files.pyrus.com/services/kb?Id=72678221-e5e8-42ee-95bb-945f3bb5cc2f" alt="PiggyPrepaidPaymentTypeSettings.png" width="1228" height="699">

---

### **Check that the plugin started**

1. Start Syrve POS
2. Open an order
3. The **Leat** button must be on the order screen
4. Open the Syrve log folder `%APPDATA%\Syrve\CashServer\Logs`. The plugin log file starts with `plugin-Resto.Front.Api.PiggyPlugin`

> <img src="https://files.pyrus.com/services/kb?Id=6b902e7c-ac08-4ec7-a37a-44ed2fba7ec4" alt="LeatButtonOverview.png" width="1920" height="1080">

If the button is missing, see the Troubleshooting chapter.

---

## **Features of work**

<div data-node="hintBlock" data-color="blue">

### **Identify the guest**

</div>

1. Press the **Leat** button on the order screen
2. Enter the guest's **e-mail** or **slide the card**
3. Press **OK**

> <img src="https://files.pyrus.com/services/kb?Id=41189642-06dc-4614-8893-cd9eb5557706" alt="PromptWindow.png" width="1920" height="1080">

**If the guest is not found**, the plugin offers to register a new one. Press **Yes** and enter the details.

> <img src="https://files.pyrus.com/services/kb?Id=e89a2206-e6ee-4e90-9768-44d35513e02b" alt="RegisterPrompt.png" width="1920" height="1080">

**If the guest exists**, the guest window opens. It shows the guest's **status**, **tier**, point **balance** and **prepaid balance**, and has five actions:

> <img src="https://files.pyrus.com/services/kb?Id=fa980c6d-600d-4d85-ad63-2a70d1c63a07" alt="GuestWindow.png" width="1920" height="1080">

| **Action** | **What it does** |
| --- | --- |
| **Earn** | Earns points by the rules set in **business.leat.com** |
| **Top Up Prepaid Card** | Adds money to the guest's prepaid balance |
| **List rewards** | Spends points on a reward |
| **Add voucher** | Redeems a voucher code |
| **Check-out** | Logs the guest out of the order |

<div data-node="hintBlock" data-color="blue">

### **Earn**

</div>

Press **Earn**. Points are earned by the earn rules configured in **business.leat.com**.

<div data-node="hintBlock" data-color="blue">

### **Top Up Prepaid Card**

</div>

1. Press **Top Up Prepaid Card**
2. Enter the sum and press **OK**

> <img src="https://files.pyrus.com/services/kb?Id=ceb52bee-e59b-4780-8a0b-3b8670eac81b" alt="TopUpPrepaidCard.png" width="1920" height="1080">

1. The prepaid product (the one from `prepaid_article`) appears in the order with this sum

> <img src="https://files.pyrus.com/services/kb?Id=4522161c-97c4-439d-9d92-347012dc6ff3" alt="PrepaidArticleInOrder.png" width="1920" height="1080">

1. Close the order. The sum goes to the guest's **prepaid balance**. The balance can be spent for rewards later

> <img src="https://files.pyrus.com/services/kb?Id=3470bc29-986f-4c36-bb52-8e2cb4f492c8" alt="PrepaidResult.png" width="1920" height="1080">

<div data-node="hintBlock" data-color="blue">

### **List rewards**

</div>

1. Press **List rewards**. All rewards from business.leat.com are shown
2. Select a reward. Points (bonuses) are spent for it

> <img src="https://files.pyrus.com/services/kb?Id=26e5beec-e694-4238-b476-ecc1cbbbead6" alt="Reward selection.png" width="1920" height="1080">

1. Choose how to redeem it:

> <img src="https://files.pyrus.com/services/kb?Id=924afb8b-004c-43c1-bc10-2aab536074dc" alt="RewardRedeemOptions.png" width="1920" height="1080">

| **Option** | **Result** | **Value taken from** |
| --- | --- | --- |
| **Reward as Gift** | A free item is added to the order; Gift card appears on the payment screen | SKU from `rewards_sku_key`, money amount from <br data-node="hardBreak">`rewards_amount_key` |
| **Reward as amount** | A **fixed** discount (not percent) | `rewards_amount_key` |
| **Reward as discount** | A **percentage** discount | `reward_percent_key` |

**Reward as Gift.** After you choose it, the plugin asks if you want to redeem one more reward. The gift card item then appears in the order. The **Piggy Gift Card** payment type has amount that set in `rewards_amount_key` of the reward in Leat dashboard, no matter which price the product has in Syrve Office.

> <img src="https://files.pyrus.com/services/kb?Id=5a3eb6e5-cc2c-402f-a702-fd12676b8a92" alt="AfterTheRewardAsGift.png" width="1920" height="1080">

> <img src="https://files.pyrus.com/services/kb?Id=9c661816-6277-4f1f-83c0-defd3be20330" alt="GiftAppearedInOrderBody.png" width="1920" height="1080">

**Reward as discount.** The discount from `discount_type` is applied to the order.

> <img src="https://files.pyrus.com/services/kb?Id=84769932-e2c7-4ab4-bb16-1e1e630c491c" alt="RewardAsDiscountOption.png" width="1920" height="1080">

<div data-node="hintBlock" data-color="blue">

### **Add voucher**

</div>

1. Press **Add voucher**
2. Enter the voucher code
3. Choose how to redeem it:

> <img src="https://files.pyrus.com/services/kb?Id=81fd6724-166b-42fb-ad3a-30f5dd07ccb0" alt="VoucherRedemptionOptions.png" width="1920" height="1080">

| **Option** | **Result** | **Value taken from** |
| --- | --- | --- |
| **Voucher as Gift** | A free dish is added to the order | SKU from `voucher_sku_key`, quantity from <br data-node="hardBreak">`voucher_amount_key` |
| **Voucher as amount** | A **fixed** discount | `voucher_amount_key` |

<div data-node="hintBlock" data-color="blue">

### **Check-out**

</div>

Press **Check-out** to log the current guest out. After that the identify / register process can be started again for another guest.

<div data-node="hintBlock" data-color="blue">

### **Automatic discount and gift card on payment**

</div>

While a guest is logged in, the plugin works by itself when the cashier opens the **Payment** screen:

- the **tier discount** is applied automatically,
- the **gift card** is applied automatically, if a reward or voucher was redeemed as gift earlier in this order.

> <img src="https://files.pyrus.com/services/kb?Id=f5434eb9-1768-46e2-b867-4df67d09ff08" alt="TierDiscountAppliedAutomatically.png" width="1920" height="1080">

---

## **Common issues and troubleshooting**

<div data-node="hintBlock" data-color="gray">

**💡 The "Leat" button is missing on the order screen**

</div>

**Causes:**

- The plugin is not installed on this terminal, or the files are in a wrong folder
- The config contains an error, so the plugin did not start

**What could be done:**

1. Check that the files are in `Plugins\Resto.Front.Api.PiggyPlugin\` **on this terminal**
2. Check the config for typos
3. Completely close Syrve POS and start it again
4. Open the Syrve log folder `%APPDATA%\Syrve\CashServer\Logs`. The plugin writes to its own log file, which starts with `plugin-Resto.Front.Api.PiggyPlugin`. Look for errors at the start of the file

---

<div data-node="hintBlock" data-color="gray">

**💡 A gift item (reward or voucher as Gift) does not appear in the order**

</div>

**Causes:**

- The product is **not included in sales** in Syrve Office (not in the price list for the place of sale)
- The SKU in the reward or voucher in business.leat.com **does not match** the SKU of the product in Syrve Office
- The SKU attribute is **empty** in the reward or voucher settings
- The attribute name in the config does not match the **Internal name** in Leat

**What could be done:**

1. Open the product in Syrve Office. Check that it is in the price list of the current place of sale
2. Compare its **Stock list code (SKU)** with the value in the reward or voucher (**Custom attributes**)
3. Fill the SKU attribute if it is empty
4. Compare `rewards_sku_key` / `voucher_sku_key` in the config with the internal names in Leat

---

<div data-node="hintBlock" data-color="gray">

**💡 The prepaid item does not appear after Top Up Prepaid Card**

</div>

**Causes:**

- The prepaid product does not exist in Syrve Office
- The SKU of the product **does not match** `prepaid_article` in the config
- `prepaid_article` is **empty** in the config

**What could be done:**

1. Check that the product exists and is in the price list of the current place of sale
2. Compare its SKU with `prepaid_article`
3. Fill `prepaid_article` if it is empty and restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Message "Voucher exists"**

</div>

**Causes:**

- The voucher code was already used or cannot be applied

**What could be done:**

1. Check the code and the voucher status in **business.leat.com**\
(**Redemptions** or **Vouchers** tab)

> <img src="https://files.pyrus.com/services/kb?Id=0eb0488a-2e89-4d7a-a23f-d2db5290da30" alt="UsedVoucherInput.png" width="1920" height="1080">

---

<div data-node="hintBlock" data-color="gray">

**💡 Tier discount is not applied**

</div>

**Causes:**

- The tier ID is not in the `discounts` setting
- The discount name in the config differs from the one in Syrve Office

**What could be done:**

1. Compare the tier ID with the number in the tier URL in Leat
2. Compare the name in the config with the discount name in Syrve Office (**exactly**)
3. Restart Syrve POS

---

<div data-node="hintBlock" data-color="gray">

**💡 Gift card is not applied on the Payment screen**

</div>

**Causes:**

- The payment type `Piggy Gift Card` is not created, or its **External payment type** is not set

**What could be done:**

1. Check the payment type as described in [Step 7](https://pyrus.com/t#kb/article/restofrontapipiggyplugin-R4dfgvQwe8K?h=15-step-7-payment-types-in-syrve-office)

---

## **Changelog**



