All CoreShop Classes (except Carriers) can be extended using Pimcore Classmaps

https://www.pimcore.org/wiki/display/PIMCORE4/Class-Mappings+-+Overwrite+pimcore+models

For Example

```xml
<CoreShop_Model_Country>\Website\Model\Country</CoreShop_Model_Country>
```

and its implementation

```php
namespace Website\Model;

class Country extends \CoreShop\Model\Country {

    /**
     * @var
     */
    public $someVar;

    /**
     * @return mixed
     */
    public function getSomeVar()
    {
        return $this->someVar;
    }

    /**
     * @param mixed $someVar
     */
    public function setSomeVar($someVar)
    {
        $this->someVar = $someVar;
    }
}
```