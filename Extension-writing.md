The framework is designed to be simply and easily extensible. Extensions can be registered with the framework by creating a file called `tests/extensions.php` in the following format--

```php
<?php

return [
    new Extension()
];

```

All extensions extend from the `Rawebone\Tapped\Extension` class. This object contains lifecycle methods for interacting with the framework--

* `boot`, which will be called when the framework is starting up
* `comparator`, which will be called when the framework looks for [custom comparisons](#creating-comparisons)
* `setup`, which is called before a test starts
* `teardown`, which is called when a test has completed
* `shutdown`, which is called when all tests have been run


## Creating Comparisons

The framework has a very dynamic method of making comparisons which allows users to hook into the process. At startup, the framework asks any registered extensions to provide their comparisons via the `Extension::comparisons()` method--

```php
<?php

use Rawebone\Tapped\Comparator;
use Rawebone\Tapped\Extension;

class MyExtension extends Extension
{
    public function comparisons(Comparator $comparator)
    {
         $comparator->register(new MyComparison);

         // -- or --

         $comparator->registerMany([new MyComparison]);
    }
}
```

Comparisons implement the `Rawebone\Tapped\Comparison` interface, which is pretty simple--

```php
<?php

use Rawebone\Tapped\Comparison;

class MyComparison implements Comparison
{
    public function compare($subject, $expectation): bool
    {
        return $subject === $expectation;
    }
}

```
