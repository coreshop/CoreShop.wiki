# Tracking Configuration

To enable different kinds of tracker, CoreShop uses DI to configure them

```php
'coreshop.tracker' => [
    DI\object('CoreShop\Tracking\Analytics\EnhancedEcommerce')
]
```

# Overview
##### External
[Google Documentation Enhanced E-Commerce](https://developers.google.com/analytics/devguides/collection/analyticsjs/enhanced-ecommerce)

#### Actions

* Product Impression        (```\CoreShop\Tracking\TrackingManager::getInstance()->trackProductImpression($product)```)
* Product View              (```\CoreShop\Tracking\TrackingManager::getInstance()->trackProductView($product)```)
* Product Action Add        (```\CoreShop\Tracking\TrackingManager::getInstance()->trackProductActionAdd($product, $quantity)```)
* Product Action Remove     (```\CoreShop\Tracking\TrackingManager::getInstance()->trackProductActionRemove($product, $quantity)```)
* Checkout                  (```\CoreShop\Tracking\TrackingManager::getInstance()->trackCheckout($cart)```)
* Checkout Complete         (```\CoreShop\Tracking\TrackingManager::getInstance()->trackCheckoutComplete($order)```)
* Checkout Step             (```\CoreShop\Tracking\TrackingManager::getInstance()->trackCheckoutStep($step, $cart, $stepNumber, $checkoutOption)```)

# Usage
#### Tracking Actions

```php
<?php

\CoreShop\Tool::loadController("Cart");

class CartController extends CoreShop_CartController {
    public function detailAction()
    {
         parent::detailAction();

         \CoreShop\Tracking\TrackingManager::getInstance()->trackProductView($this->view->product);
    }
}


```