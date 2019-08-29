## CakePHP version map

| IdeHelper plugin | CakePHP core | PHP min |
|---|---|---|
|1.x|3.x|PHP 5.6|
|2.x (planned, cake4 branch)|4.x|PHP 7.2|

The CakePHP 2.x documentation and a detailed article can be found at http://www.dereuromark.de/2012/06/12/geocoding-with-cakephp/

### Useful tips
By default, the custom finder only returns the virtual "distance" field.
If you want all fields to be retrieved by default, use Query::autoFields(true) on top of your query settings:
```php
return $this->find('all')->find('distance', $options)->where(...)->autoFields(true);
```

### Migration guide from 2.x
* The behavior is now added inside `Table::initialize()`:
  ```php
	public function initialize(array $config) {
		$this->addBehavior('Geo.Geocoder', [
				'address' => [
					'street', 'postal_code', 'city',
				]
		]);

		parent::initialize($config);
	}
  ```
* Use the custom finder `Query::find('distance', $options)` instead of adding virtual fields.
* The config option `before` is now `on`.