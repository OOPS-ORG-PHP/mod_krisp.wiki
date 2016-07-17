## SYNOPSIS

```php
(bool) KRISP::debug ([(bool) $switch = true])
(bool) krisp_set_debug ((krisp) $link[, (bool) $switch = true])
```

***$link***
> Return value of the [[krisp_open|API-krisp_open]] api. This argument is only required on Procedural style.

***$swtich*** (optional)
> If set true, print [libkrisp](https://github.com/Joungkyun/libkrisp) debug message and set false, don't print debug message. If switch not set, default value is true.

## DESCRIPTION
Print [libkrisp](https://github.com/Joungkyun/libkrisp) debug messages to standard out.


## RETURN VALUE

This api always return true.

## EXAMPLE

### Object oriented style
```php
<?php
$kr = new KRISP;
$kr->debug (true); // debug on
?>
```

### Procedural style
```php
<?php
if ( ($kr = krisp_open (null, $error)) === false ) {
    echo "ERROR: {$error}\n";
    exit (1);
}
krisp_set_debug ($kr, true); // debug on
?>
```

## See Also

[[KRISP::__construct|API-krisp_open]], [[KRISP::close|API-krisp_close]], [[KRISP::search|API-krisp_search]], [[KRISP::searchEx|API-krisp_search_ex]], [[KRISP::mtimeInterval|API-krisp_set_mtime_interval]]