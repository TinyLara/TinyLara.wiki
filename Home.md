Document of TinyLara
--

## Overview

* [Install](#install)
* [Router](#router)
* [View](#view)

### Install

Download it:
```bash
git clone https://github.com/TinyLara/TinyLara
cd TinyLara
```

Install dependences:
```bash
composer install
```

Run it:
```bash
cd public && php -S 127.0.0.1:3000
```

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

> [Router documentation](https://github.com/TinyLara/TinyLara/wiki/Router)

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

> [View documentation](https://github.com/TinyLara/TinyLara/wiki/View)