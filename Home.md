Document of TinyLara
--

### Overview

* [Router](#router)
* [View](#view)

### Router

Router supports GET / POST / ANY, `config/routes.php`:

```php
// GET homepage
Route::get('/', 'HomeController@index');
// GET
Route::get('foo', function() {
  echo "GET Foo!";
});
// POST
Route::post('foo', function() {
  echo "POST Foo!";
});
// ANY: GET or POST
Route::any('foo', function() {
  echo "ANY Foo!";
});
```

### View

You can just return `View::make('foo')`:

`app/controllers/HomeController.php`:
```php
return View::make('home')->with('article',Article::first())
                          ->withTitle('TinyLara :-D')
                          ->withFooBar('foo_bar');
```

`app/views/home.php`:
```php
<?php echo $title ?>
<?php echo $foo_bar ?>
```
