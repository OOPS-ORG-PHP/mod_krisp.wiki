## SYNOPSIS

```php
(string) krisp_netmask ((string) $ip, (string) $mask)
```

***$ip***
> dotted IPv4 address

***$mask***
> dotted network mask

## DESCRIPTION
returns dotted network address about given IPv4 address and network mask.


## RETURN VALUE

Return dotted network address on success, otherwise return false.

## EXAMPLE

```php
<?php
# resutls:
#     10.0.0.0
print_r (krisp_network ('10.0.0.3', '255.255.255.224'));
?>
```

## See Also
[[krisp_netmask|API-krisp_netmask]], [[krisp_broadcast|API-krisp_broadcast]], [[krisp_mask2prefix|API-krisp_mask2prefix]],
[[krisp_prefix2mask|API-krisp_prefix2mask]]
