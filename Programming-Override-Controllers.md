CoreShop implements a default behavior for Checkout, Cart, User, etc. If you need to change some of this behavior, you can override the Controller using your Template.

For example, if you need to override the CartController, you can do so like:

```
<?php

require(CORESHOP_PATH . "/controllers/CartController.php");

class CoreShopTemplate_CartController extends CoreShop_CartController {

    public function init()
    {
        parent::init();
    }
}

```

Be aware that the Namespace needs to be CoreShopTemplate!