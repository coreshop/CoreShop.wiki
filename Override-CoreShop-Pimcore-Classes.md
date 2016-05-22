# Override CoreShop Pimcore Classes
Sometimes you have to use a different Object Class for CoreShop Pimcore Classes (for example instead of the CoreShopProduct Class). 

As example we take the Product Class.

To do that, you need to create your own Pimcore-Class (eg. WebsiteProduct) and import CoreShopProduct Class Definition into it. 

1. Create your product pimcore class
2. Create your custom product class which inherits from CoreShop\Model\Product. (eg. Website\Model\Product)
3. Set the parent class of your WebsiteProduct to Website\Model\Product.
4. Override the static variable $pimcoreClass to your new Pimcore-Class: 'Pimcore\\Model\\Object\\WebsiteProduct'
6. add a classmap for "CoreShop\Model\Product" to "Website\Model\Product"
7. voila, CoreShop is now using your custom Product class.

This procedure works for all CoreShop Pimcore Classes and Field-Collections.