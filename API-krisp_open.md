## SYNOPSIS

```php
(krisp_object) new KRISP ([database, [error]])
(krisp_resource) krisp_open ([database, [error]])
```

***database*** (optional)
> Specifies krisp database file path. If you give empty value or undef, libkrisp is executes by default value that set libkrisp compile times.
>
> The value of this argument is affected by PHP ***[open_basedir](http://php.net/manual/en/ini.core.php#ini.open-basedir)*** option.

***error*** (optional)
>Set this variable, if occurs error on open method, allocates error messages on this variable.


## DESCRIPTION
Open the krisp database.

## EXAMPLE

### Object oriented style
```php
$kr = new KRISP;
```

### Procedural style
```php
if ( ($kr = krisp_open (null, $error)) === false ) {
    echo "ERROR: {$error}\n";
    exit (1);
}
```

## See Also

[[KRISP::close|API-krisp_close]]