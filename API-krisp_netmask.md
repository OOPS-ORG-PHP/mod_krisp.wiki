## SYNOPSIS

```php
(stdClass object) krisp_netmask ((string) $start, (string) $end)
```

***$start***
> first address of given range

***$end***
> last address of given range

## DESCRIPTION
returns minimum network mask include start IP and end IP.


## RETURN VALUE

stdClass object that includes follows attributes:

```php
stdClass Object
(
    [mask] => 255.255.255.128
    [prefix] => 25
)
```

## EXAMPLE

```php
<?php

$start = '192.168.10.51';
$end   = '192.168.10.121';

# resutls:
#     stdClass Object
#     (
#         [mask] => 255.255.255.128
#         [prefix] => 25
#     )
print_r (krisp_netmask ($start, $end));
?>
```

## See Also
[[krisp_network|API-krisp_network]], [[krisp_broadcast|API-krisp_broadcast]], [[krisp_mask2prefix|API-krisp_mask2prefix]],
[[krisp_prefix2mask|API-krisp_prefix2mask]]
