CoreShop implements a default behavior for Checkout, Cart, User, etc. If you need to change some of this behavior, you can override the Controller using your Template.

For example, if you need to override the CartController, you can do so like:

```
<?php

\CoreShop\Tool::loadController("Cart");

class CoreShopTemplate_CartController extends CoreShop_CartController {

    public function init()
    {
        parent::init();
    }
}

```

# Override in your Website
You can also override the Controller in your website. For example we would like to override the CartController. Simply create the file "website/controllers/CartController.php" with following code:

```
<?php

\CoreShop\Tool::loadController("Cart");

class CartController extends CoreShop_CartController {

    public function init()
    {
        parent::init();
    }
}

```
