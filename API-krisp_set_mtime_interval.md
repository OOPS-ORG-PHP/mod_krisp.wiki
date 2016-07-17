## SYNOPSIS

```php
(bool) KRISP::mtimeInterval ((int) $sec)
(bool) krisp_set_debug ((krisp) $link, (int) $sec)
```

***$link***
> Return value of the [[krisp_open|API-krisp_open]] api. This argument is only required on Procedural style.

***$sec***
> Peroid of database modified time check. If you set 0, libkrisp don’t check changes of database. Unit is second.

## DESCRIPTION
From [libkrisp](https://github.com/Joungkyun/libkrisp) 3.1.0, [libkrisp](https://github.com/Joungkyun/libkrisp) is periodically to detect database changes. If [libkrisp](https://github.com/Joungkyun/libkrisp) detects database changes, internally to close database and will open database again.

[libkrisp](https://github.com/Joungkyun/libkrisp) checks change of database per 3600 seconds. This method is enabled to change check-peroid of database.

## RETURN VALUE

This api always return true.

## EXAMPLE

### Object oriented style
```php
<?php
$kr = new KRISP;
$kr->mtimeInterval (3600);
?>
```

### Procedural style
```php
<?php
if ( ($kr = krisp_open (null, $error)) === false ) {
    echo "ERROR: {$error}\n";
    exit (1);
}
krisp_set_mtime_interval ($kr, 3600);
?>
```

## See Also

[[KRISP::__construct|API-krisp_open]], [[KRISP::close|API-krisp_close]], [[KRISP::search|API-krisp_search]], [[KRISP::search_ex|API-krisp_search_ex]], [[KRISP::debug|API-krisp_set_debug]]