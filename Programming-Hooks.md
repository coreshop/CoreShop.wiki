# Controller Hooks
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


# Action Hooks
 - actionHook.country

You can hook into any action by returning a function in the EventManager.

```
Pimcore::getEventManager()->attach("actionHook.country", function() {
    return function() {
        return Country::getById(3);
    };
});
```