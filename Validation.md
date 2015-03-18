### Example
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

### Available Validation Rules

1. required
2. email
3. min:6
4. max:128
5. numeric
6. integer