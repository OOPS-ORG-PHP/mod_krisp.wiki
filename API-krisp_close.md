## SYNOPSIS

```php
(void) KRISP::close (void)
(void) krisp_close ((krisp) $link)
```

***$link***
> Return value of the [[krisp_open|API-krisp_open]] api. This argument is only required on Procedural style.

## DESCRIPTION

Close the krisp database handle.

## EXAMPLE

### Object oriented style
```php
<?php
$kr = new KRISP;
$r = $kr->searchEx ('naver.com', 'krisp');
print_r ($r);
$kr->close ();
?>
```

### Procedural style
```php
<?php
if ( ($kr = krisp_open (null, $error)) === false ) {
    echo "ERROR: {$error}\n";
    exit (1);
}
$r = krisp_search_ex ($rk, 'naver.com', 'krisp');
print_r ($r);
krisp_close ($kr);
?>
```

## See Also

[[KRISP::__construct|API-krisp_open]], [[KRISP::search|API-krisp_search]], [[KRISP::searchEx|API-krisp_search_ex]], [[KRISP::mtimeInterval|API-krisp_set_mtime_interval]], [[KRISP::debug|API-krisp_set_debug]]