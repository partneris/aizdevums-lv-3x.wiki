![alt_text](https://partneris.lv/image/data/partneris-logo/partneris-logo-320x73.png)
## Short Description

This OpenCart extension will allow customer to select as payment method credit from aizdevums.lv.

## Demonstration

* [Frontend Demo](https://opencartcart.com/pdcoc3/index.php?route=product/product&product_id=43)
* [Backend Admin Demo](https://opencartcart.com/pdcoc3/admin/index.php?route=extension/module/dual_price)
    * Username: `demo`
    * Password: `demo`(without update permissions).

## Instalation
1. Make a backup of store files and database before you install the module (just a healthy habit).
2. Go to admin `Extensions -> Extension Installer` and upload file _aizdevums-lv-payment-oc3.0.x_v.x.x.x.ocmod.zip_.
3. Go to admin `Extensions -> Modifications` and click the Refresh button.
4. Go to admin <code><em>Extensions -> Extensions -> [Payments] -> find Aizdevums</em></code> and click "<em>Install</em>".
5. Find "Aizdevums" and click "Edit".
6. A page will open with a form you need to fill:

**"Production Mode"**: leave unchecked for test mode, check for production mode;

**"Minimum"**: write the minimum amount that must be achieved to activate this module, it should be 70, but  (see it here http://www.aizdevums.lv/);

**"Partner Code"**: this code you must get from http://www.aizdevums.lv/;

**"Order Status"**: write order status after payment;

**"Geo Zone"**: a geo zone to which this method will be available (usually all zones in Latvia);

**"Status"**: select status "enabled";

**"Sort Order"**: enter sort order.

**"Calculator ID"**: must be obtained from aizdevums.lv (each store and each language has its own Calculator ID).

Then save changes by clicking "save" (saglabāt/cохранить).

7. Go to admin system -> `Localisation` -> `Languages` and make sure that code for "latvian" language is "lv" and code for "russian" language is "ru".

**Now you can use the module!**

### Admin Screenshots

![alt_text](https://partneris.lv/image/documentation/aizdevums-lv-3x/aizdevums_form.png)

![alt_text](https://partneris.lv/image/documentation/aizdevums-lv-3x/aizdevums_settings.png)

### Srorefront Screenshot

![alt_text](https://partneris.lv/image/documentation/aizdevums-lv-3x/calculator.png)

![alt_text](https://partneris.lv/image/documentation/aizdevums-lv-3x/aizdevums_checkout.png)

&nbsp;
&nbsp; 

[![alt_text](https://partneris.lv/image/data/button/buy-this-extension-button1.png "Buy This Extension by Partneris")](https://partneris.net/price-dual-currency-display-extension-for-opencart)
&emsp;
[![alt_text](https://partneris.lv/image/data/button/website-development-button2.png "Website Development by Partneris")](https://partneris.net/)



