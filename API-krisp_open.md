## SYNOPSIS

```php
(object) new KRISP ([(string) $database [, (string) &$error]])
(resource) krisp_open ([(string) $database [, (string) &$error]])
```

***$database*** (optional)
> Specifies krisp database file path. If you give empty value or undef, libkrisp is executes by default value that set libkrisp compile times.
>
> The value of this argument is affected by PHP ***[open_basedir](http://php.net/manual/en/ini.core.php#ini.open-basedir)*** option.

***$error*** (optional)
>Set this variable, if occurs error on open method, allocates error messages on this variable.


## DESCRIPTION
Open the krisp database.


## RETURN VALUE

The return type of KRISP::__consruct is object that called ***KRISP object***, and the return type of ***krisp_open*** is resource that called ***krisp link***.

```php
<?php
# print object(KRISP)#1 (0) {}
var_dump (new KRISP);
# print string(10) "krisp link"
var_dump (get_resource_type (krisp_open ()));
?>
```

## EXAMPLE

### Object oriented style
```php
<?php
$kr = new KRISP;
?>
```

### Procedural style
```php
<?php
if ( ($kr = krisp_open (null, $error)) === false ) {
    echo "ERROR: {$error}\n";
    exit (1);
}
?>
```

## See Also

[[KRISP::close|API-krisp_close]], [[KRISP::search|API-krisp_search]], [[KRISP::searchEx|API-krisp_search_ex]], [[KRISP::debug|API-krisp_set_debug]], [[KRISP::mtimeInterval|API-krisp_set_mtime_interval]]