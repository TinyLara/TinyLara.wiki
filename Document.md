Document of TinyLara
--

### Overview

* [Router](#Router)
* [View](#View)

### Router

Router of TinyLara supports GET / POST / ANY:

```php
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

```php
return View::make('home')->with('article',Article::first())
                          ->withTitle('TinyLara :-D')
                          ->withFooBar('foo_bar');
```
