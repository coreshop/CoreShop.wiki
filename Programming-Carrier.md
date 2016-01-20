CoreShop already has a feature for Carriers. But if you need some different shipping cost calculation, you can implement your own Carrier Plugin. 

To implement a custom Carrier, you need to implement the class CoreShop\Model\Carrier. Than you need to create a Carrier in CoreShop and fill the "class" column in the database table "coreshop_carriers".

You can find a example implementation [here](https://github.com/dpfaffenbauer/coreshop-carrier-custom)