Objects should not be changed directly within Pimcore.

If you need some extra fields in any object, you can hook into "install.class.preCreate"

For example:

```
\CoreShop\Plugin::getEventManager()->attach("install.class.preCreate", array($this, "installClassPreCreate"));
```

```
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