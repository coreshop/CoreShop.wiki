To compare some products, the default CoreShop Theme provides already a controller and some interactivity. 

**Compare Values**

To compare real values you need to add a Hook to your Theme. In your `CoreShopTemplate\Controller\Action.php` add:

```php
 \CoreShop\Plugin::getEventManager()
       ->attach(
          'compare.products', array( '\CoreShopTemplate\Helper\ProductCompare', 'compareProductParams' )
       );
```

**Compare Helper:**

```php

<?php
namespace CoreShopTemplate\Helper;

class ProductCompare {

    static $language = 'en';

    public function compareProductParams( $e )
    {
        self::$language = $e->getParam('language');

        $products = $e->getParam('products');

        if (empty($products))
        {
            return false;
        }

        $values = array();

        foreach( $products as $product ) 
        {
            $params = array();

            $params[] = array(
               'name' => "name",
               'value' => "value"
            );

            $values[ $product->getId() ] = $params;

        }

        $e->stopPropagation(true);

        return $values;

    }
```

add your own logic in `scripts/coreshop/compare/list.php` if you want.