## SYNOPSIS

```php
(bool) KRISP::search ((string) $host)
(bool) krisp_search ((krisp) $link, (string) $host)
```

***$link***
> Return value of the [[krisp_open|API-krisp_open]] api. This argument is only required on Procedural style.

***$host***
> Searching host or IP address

## DESCRIPTION
Returns network information about given host that includes network information, nation information and isp information.

Basically, this method search at krisp table. If you want to search at other table, you can use [[KRISP::search_ex|API-krisp_search_ex]] method.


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

[[KRISP::__construct|API-krisp_open]], [[KRISP::close|API-krisp_close]], [[KRISP::search_ex|API-krisp_search_ex]], [[KRISP::mtimeInterval|API-krisp_set_mtime_interval]], [[KRISP::debug|API-krisp_set_debug]]