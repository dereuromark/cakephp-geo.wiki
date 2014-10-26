The Cake2.x documentation and a detailed article can be found at http://www.dereuromark.de/2012/06/12/geocoding-with-cakephp/

This aims to be for CakePHP3.0+ versions.

### Useful tips
By default the custom finder only returns the virtual "distance" field.
If you want all fields to be retrieved by default, use Query::autoFields(true) on top of your query settings:
```php
return $this->find('all')->find('distance', $result)->where(...)->autoFields(true);
```