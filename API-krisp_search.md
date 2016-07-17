## SYNOPSIS

```php
(stdClass object) KRISP::search ((string) $host)
(stdClass object) krisp_search ((krisp) $link, (string) $host)
```

***$link***
> Return value of the [[krisp_open|API-krisp_open]] api. This argument is only required on Procedural style.

***$host***
> Searching host or IP address

## DESCRIPTION
Returns network information about given host that includes network information, country information and ISP information.

Basically, this method search at krisp table. If you want to search at other table, you can use [[KRISP::search_ex|API-krisp_search_ex]] method.


## RETURN VALUE

return ***stdClass object*** that include follow members:

```php
stdClass Object
(
    [host] => naver.com
    [ip] => 125.209.222.142
    [start] => 125.209.192.0
    [end] => 125.209.255.255
    [netmask] => 255.255.192.0
    [network] => 125.209.192.0
    [broadcast] => 125.209.255.255
    [icode] => NHN-NET
    [iname] => 네이버비즈니스플랫폼 주식회사
    [ccode] => KR
    [cname] => Korea, Republic of
)
```

## EXAMPLE

### Object oriented style
```php
<?php
$kr = new KRISP;
$r = $kr->search ('naver.com');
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
$r = krisp_search ($rk, 'naver.com');
print_r ($r);
krisp_close ($kr);
?>
```

## See Also

[[KRISP::__construct|API-krisp_open]], [[KRISP::close|API-krisp_close]], [[KRISP::search_ex|API-krisp_search_ex]], [[KRISP::mtimeInterval|API-krisp_set_mtime_interval]], [[KRISP::debug|API-krisp_set_debug]]