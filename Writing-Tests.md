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

## Assertions

The system comes with a basic range of assertions for common operations--

* `toEqual($x)`
* `notToEqual($x)`
* `toBeTrue()`
* `toBeFalse()`
* `toBeNumeric()`
* `toBeIntegral()`
* `toBeString()`
* `toBeAnInstanceOf($x)`
* `toHaveCount($x)` _(arrays only)_
* `toContainKey($x)` _(arrays only)_
* `toContainValue($x)` _(arrays only)_

This default set can be easily expanded on for your needs by [writing a custom comparison](https://github.com/nrawe/tapped/wiki/extension-writing#comparisons).


## Todos

There are times when you want to prototype out some code, I get that. As such you can swap `test` for `todo`--

```php
<?php

use function Rawebone\Tapped\{test, todo};

todo('This will not be executed', function ($expect) {

});
```


