## SYNOPSIS

```php
(unsigned int) krisp_mask2prefix ((string) $mask)
```

***$mask***
> dotted network mask

## DESCRIPTION
returns [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) value about given network mask.


## RETURN VALUE

integer 

## EXAMPLE

```php
<?php
# resutls:
#     27
print_r (krisp_mask2prefix ('255.255.255.224'));
?>
```

## See Also
[[krisp_netmask|API-krisp_netmask]], [[krisp_network|API-krisp_network]], [[krisp_broadcast|API-krisp_broadcast]],
[[krisp_prefix2mask|API-krisp_prefix2mask]]
