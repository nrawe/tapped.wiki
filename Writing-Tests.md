Tapped has been written to try and make it as simple as possible to use. It has zero configuration, to reduce the cognitive load in getting started. When run, the framework will look for a directory called `tests` in the current working directory. It will then iterate through this folder looking for files matching `/*Test.php/`.

A test file looks like--

```php
<?php

// tests/MyTest.php

use function Rawebone\Tapped\test;

test('My Test', function ($expect) {

});

```

## Real World Example

```php
<?php

use Calculator;
use function Rawebone\Tapped\test;


test(Calculator::class, function ($expect) {

    $calc = new Calculator();

    $expect($calc->add(1, 2))
        ->toEqual(3)
        ->when('Basic addition can be performed')
    ;


});

```

This will give the following output--

```tap
TAP version 13
# Calculator
ok 1 Basic addition can be performed
1..1
# tests 1
# pass  1
# fail  0
```
