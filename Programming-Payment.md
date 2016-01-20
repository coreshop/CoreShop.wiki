CoreShop uses Pimcore Plugins for Payment.

You can create your own Payment Plugin by implementing following the class CoreShop\Model\Plugin\Payment and the Controller CoreShop\Controller\Action\Payment.

To notify CoreShop that a Payment Plugin is available you need to hook into "payment.getProvider" by:

```
CorePlugin::getEventManager()->attach("payment.getProvider", function($e) {
   return CoreShop\Model\Plugin\Payment; //Your Payment Class
});
```

You can take a look at the example payment Providers:

- [Payunity](https://github.com/dpfaffenbauer/pimcore-payunity)
- [Bankwire](https://github.com/dpfaffenbauer/coreshop-bankwire)
- [Cash on Delivery](https://github.com/dpfaffenbauer/coreshop-cod)