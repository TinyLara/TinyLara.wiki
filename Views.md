Views are stored in the app/views directory. TinyLara provides a pure PHP view processor only which is really simple to use.

###Basic Views
If you want to load the view at app/views/home.php, you should just do this:
```php
return View::make('home');
```

###Views In Sub Directory

Of course, views may also be nested within sub-directories of the app/views directory. For example, if your view is stored at app/views/admin/profile.php, it should be returned like so:

```php
return View::make('admin.profile');
```

###Passing Data To Views
Basic method:
```php
return View::make('home')->with('title', 'TinyLara'); // $title in view
```
Elegant method 1:
```php
return View::make('home')->withAuthor('JohnLui'); // $author in view
```
Elegant method 2:
```php
return View::make('home')->withBigBrother('Laravel'); // $big_brother in view
```

###JSON support
```php
$data = ['success'=>1, 'name'=>'TinyLara'];
return View::json($data);
```

###String
If you want to show some words on the page directly, just return a String in Controller.
```php
return 'I just want to tell you this.';
```