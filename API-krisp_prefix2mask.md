## SYNOPSIS

```php
(string) krisp_prefix2mask ((int) $cidr)
```

***$cidr***
> returns dotted subnet mask about given [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

## DESCRIPTION
returns dotted subnet mask about given [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing).


## RETURN VALUE

dotted address

## EXAMPLE

```php
<?php
# resutls:
#     255.255.255.224
print_r (krisp_prefix2mask (27));
?>
```

## See Also
[[krisp_netmask|API-krisp_netmask]], [[krisp_network|API-krisp_network]], [[krisp_broadcast|API-krisp_broadcast]],
[[krisp_mask2prefix|API-krisp_mask2prefix]]
