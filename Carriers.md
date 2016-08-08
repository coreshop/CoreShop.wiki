## Until Build 87

Shipping prices have been calculated using Ranges. Ranges can be defined by price or weight. Prices are defined using a Zone and a Range. For example (Range is defined as the total cart weight):

| Range | 0-100 | 100-400 | 400-1000 | 1000-10000 |
|---|---|---|---|---|
| Europe | 10 | 20 | 30 | 35 |
| America | 20 | 30 | 50 | 80 |
| Asia | 20 | 40 | 50 | 100 |

The shipping for Europe with a cart-weight of 150kg would be 20.

[[https://github.com/coreshop/CoreShop/blob/master/docs/img/carriers.png]]

## Since Build 88

Since Build 88 CoreShop uses "Shipping Rules". Within shipping rules you can define which conditions must be true for which actions. So for example:

Carrier "A" only delivers to Europe and only with a max-weight of 100kg. The price is 5€ + 10% fee.

Your Rule would now look like this:
[[https://github.com/coreshop/CoreShop/blob/master/docs/img/carrier/example1-conditions.png]]

Your Action would look like this:
[[https://github.com/coreshop/CoreShop/blob/master/docs/img/carrier/example2-action.png]]

### Add your own Conditions/Actions
Shipping Rules are designed to be extendable. You can add your own conditions or actions for shipping price calculation.

#### Example Condition

```php
<?php
//Random.php

namespace CoreShop\Model\Carrier\ShippingRule\Condition;

use CoreShop\Model;
use CoreShop\Model\Carrier\ShippingRule;
use CoreShop\Tool;

class Random extends AbstractCondition
{
    public $type = 'random';

    public function checkCondition(Model\Cart $cart, Model\User\Address $address, ShippingRule $shippingRule) {
        return (bool)random_int(0, 1);
    }
}

```

```js
//random.js
pimcore.registerNS('pimcore.plugin.coreshop.carrier.shippingrules.conditions.random');

pimcore.plugin.coreshop.carrier.shippingrules.conditions.random = Class.create(pimcore.plugin.coreshop.rules.conditions.abstract, {
    type : 'random',

    getForm : function () {
        this.form = Ext.create('Ext.form.FieldSet', {
            items : [

            ]
        });

        return this.form;
    }
});

```

```php
<?php
//Your Plugin.php
class Plugin extends PluginLib\AbstractPlugin implements PluginLib\PluginInterface
{
    public function init()
    {
        parent::init();

        ShippingRule::addCondition("random");
    }
}
```

You can find more examples in the CoreShopExamples Project [https://github.com/coreshop/CoreShopExamples](https://github.com/coreshop/CoreShopExamples)