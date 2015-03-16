Document of TinyLara
--

## Overview

* [Install](#install)
* [Router](#routing)
* [View](#views)
* [Validation](#validation)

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

### Routing

You will define all of the routes for your application in the `config/routes.php` file:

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

> [Routing documentation](https://github.com/TinyLara/TinyLara/wiki/Routing)

### Views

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

> [Views documentation](https://github.com/TinyLara/TinyLara/wiki/Views)

### Validation

```php
$data = ['title'=>'你是谁？?', 'email'=>'1@baiducom'];
$validator = $this->validate($data, [
  'title' => 'required|min:3|max:4',
  'email' => 'required|email',
]);
if ( !$validator->success ) {
  foreach ($validator->errors as $error) {
    echo $error.'<br>';
  }
}
```
> [Validation documentation](https://github.com/TinyLara/TinyLara/wiki/Validation)