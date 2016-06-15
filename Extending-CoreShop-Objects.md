CoreShop-Objects (like CoreShopProduct or CoreShopOrder) should not be changed directly within Pimcore.

**There are two ways of adding custom Fields:**

## Extending CoreShop Classes with a Hook

If you need some extra fields in any object, you can hook into "install.class.preCreate"

For example:

```php
\Pimcore::getEventManager()->attach("install.class.preCreate", array($this, "installClassPreCreate"));
```

```php
    public function installClassPreCreate($e)
    {
        $className = $e->getParam("className");
        $json = $e->getParam("json");

        if($className == "CoreShopProduct")
        {
            $e->stopPropagation(true);
            return $this->installClassCoreShopProduct($json);
        }
        
        return false;
    }

    public function installClassCoreShopProduct($json)
    {
        $jsonArray = \Zend_Json::decode($json);

        $jsonArray['layoutDefinitions']['childs'][0]['childs'][] = array(
            "fieldtype" => "panel",
            "labelWidth" => 100,
            "name" => "MyTab",
            "title" => "MyTab",
            "datatype" => "layout",
            "childs" => array(
                array
                (
                    'fieldtype' => 'checkbox',
                    'defaultValue' => 0,
                    'queryColumnType' => 'tinyint(1)',
                    'columnType' => 'tinyint(1)',
                    'phpdocType' => 'boolean',
                    'name' => 'needsPersonalData',
                    'title' => 'Braucht Daten',
                    'tooltip' => '',
                    'mandatory' => false,
                    'noteditable' => false,
                    'index' => false,
                    'locked' => NULL,
                    'style' => '',
                    'permissions' => NULL,
                    'datatype' => 'data',
                    'relationType' => false,
                    'invisible' => false,
                    'visibleGridView' => false,
                    'visibleSearch' => false,
                ), 
                array
                (
                    'fieldtype' => 'checkbox',
                    'defaultValue' => 0,
                    'queryColumnType' => 'tinyint(1)',
                    'columnType' => 'tinyint(1)',
                    'phpdocType' => 'boolean',
                    'name' => 'needsDoublePersonalData',
                    'title' => 'Braucht 2x Daten',
                    'tooltip' => '',
                    'mandatory' => false,
                    'noteditable' => false,
                    'index' => false,
                    'locked' => NULL,
                    'style' => '',
                    'permissions' => NULL,
                    'datatype' => 'data',
                    'relationType' => false,
                    'invisible' => false,
                    'visibleGridView' => false,
                    'visibleSearch' => false,
                )
            )
        );

        return \Zend_Json::encode($jsonArray);
    }
```

## Use your Custom Class (eg. CoreShopProduct)

You can use a Custom Class for all Objects/FieldDefinitions/ObjectBricks CoreShop is using. Your class needs to have the same properties as eg. CoreShopProduct has, but your class will never be overwritten by the CoreShop Updater.

**How you use your Product Class for CoreShop:**

1. Create your Product Class (eg. CustomProduct) and add all Fields that CoreShopProduct uses
2. Let your Object-Class (FieldCollection or Objectbrick) extend from a PHP Class (eg. Website\Model\Product).
3. Create Website\Model\Product and change the static variable $product to Website\Model\Product:

```php
namespace Website\Model;

class Product extends \CoreShop\Model\Product {
    /**
     * Pimcore Object Class.
     *
     * @var string
     */
    public static $pimcoreClass = 'Pimcore\\Model\\Object\\TestProduct';
}
```

Now, CoreShop is always using your Product class, you can now extend or overwrite it.