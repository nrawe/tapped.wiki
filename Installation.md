You can find us on [Packagist](https://packagist.org/packages/nrawe/tapped)--

```bash
$ composer require --dev nrawe/tapped
```

The best way to run the tool is to add it as a [custom command to composer](https://getcomposer.org/doc/articles/scripts.md#writing-custom-commands)--

```json
{
    "scripts": {
        "tap": "tapped"
    }
}
```

Running `$ composer tap` will then run the framework. Tapped provides the client side of the TAP, but you'll need a harness to interpret the results. For this, I recommend using [faucet](https://github.com/substack/faucet). Once installed, you can hook into this by--

```json
{
    "scripts": {
        "tap": "tapped | faucet"
    }
}
```


This will then give you pretty output, such as--

![image](https://cloud.githubusercontent.com/assets/12103097/20767782/7844da18-b733-11e6-9c69-b7faa9cb555b.png)



