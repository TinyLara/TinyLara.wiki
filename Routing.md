You will define all of the routes for your application in the `config/routes.php` file. A basic route accept a URI and a Closure(or a 'Controller@method' String):

###Basic GET Route:
```php
Route::get('/', function() {
  echo 'Hello World';
});
```
Or:
```php
Route::get('/', 'HomeController@index');
```

###Other Basic Routes:
```php
// POST
Route::post('foo/bar', 'FooController@bar');
// GET or POST
Route::any('foo/bar', 'FooController@bar');
```

### Route filter

```php

Route::filter(function() {
  return isset($_GET['token']) && $_GET['token'] == 1;
}, function(){
  Route::any('bar', function() {
    echo "Bar!<br>Filter Success!";
  });
});
```