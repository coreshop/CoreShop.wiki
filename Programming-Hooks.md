CoreShop uses Hooks to call Pimcore-Plugins from template files.

Hooks are currently not consistently implemented.

For example on the product-detail template file (in Demo Shop):

```
<?=\CoreShop\Plugin::hook("product-detail-bottom", array("product" => $this->product))?>
```

# Action Hooks
Current available Action Hooks:
 - Cart
    - cart.preAdd
    - cart.postAdd
    - cart.preRemove
    - cart.postRemove
    - cart.preModify
    - cart.postModify
 - Order State
    - orderstate.process.post
 - Order
    - order.created
 - User
    - user.postAdd
 - Install
    - install.post
 - Controller
    - controller.init
 - Base
    - country (Get Default Country if it couldn't be determined)

You can hook into any action by returning a function in the EventManager.

```
Plugin::getEventManager()->attach("actionHook.country", function() {
    return function() {
        return Country::getById(3);
    };
});
```

# View Hooks
 - product-left-column
 - product-detail-bottom