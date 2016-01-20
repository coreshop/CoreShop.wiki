CoreShop uses Hooks to call Pimcore-Plugins from template files.

Hooks are currently not consistently implemented.

For example on the product-detail template file (in Demo Shop):

```
<?=\CoreShop\Plugin::hook("product-detail-bottom", array("product" => $this->product))?>
```

Current available Hooks:
 - Cart
    - cart.preAdd
    - cart.postAdd
    - cart.preRemove
    - cart.postRemove
    - cart.preModify
    - cart.postModify
 - User
    - user.postAdd
 - Install
    - install.post
 - Controller
    - controller.init