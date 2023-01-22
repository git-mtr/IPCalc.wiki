New object from class IPv4Network()
```
 network = ipaddress.IPv4Network(ip + '/' + suffix, strict=False)
```

### Debug 

Show infos from module and inside class 
```
>>> import ipaddress
>>> ipaddress
<module 'ipaddress' from '/usr/lib/python3.10/ipaddress.py'>
>>> ipaddress.IPv4Network
<class 'ipaddress.IPv4Network'>
>>> print(dir(ipaddress.IPv4Network))

['_ALL_ONES'
 '__class__'
 '__contains__'
 '__delattr__'
 '__dict__'
 '__dir__'
 '__doc__'
 '__eq__'
 '__format__'
 '__ge__'
 '__getattribute__'
 '__getitem__'
 '__gt__'
 '__hash__'
 '__init__'
 '__init_subclass__'
 '__iter__'
 '__le__'
 '__lt__'
 '__module__'
 '__ne__'
 '__new__'
 '__reduce__'
 '__reduce_ex__'
 '__repr__'
 '__setattr__'
 '__sizeof__'
 '__slots__'
 '__str__'
 '__subclasshook__'
 '__weakref__'
 '_address_class'
 '_check_int_address'
 '_check_packed_address'
 '_explode_shorthand_ip_string'
 '_get_networks_key'
 '_ip_int_from_prefix'
 '_ip_int_from_string'
 '_is_subnet_of'
 '_make_netmask'
 '_max_prefixlen'
 '_netmask_cache'
 '_parse_octet'
 '_prefix_from_ip_int'
 '_prefix_from_ip_string'
 '_prefix_from_prefix_string'
 '_report_invalid_netmask'
 '_reverse_pointer'
 '_split_addr_prefix'
 '_string_from_ip_int'
 '_version'
 'address_exclude'
 'broadcast_address'
 'compare_networks'
 'compressed'
 'exploded'
 'hostmask'
 'hosts'
 'is_global'
 'is_link_local'
 'is_loopback'
 'is_multicast'
 'is_private'
 'is_reserved'
 'is_unspecified'
 'max_prefixlen'
 'num_addresses'
 'overlaps'
 'prefixlen'
 'reverse_pointer'
 'subnet_of'
 'subnets'
 'supernet'
 'supernet_of'
 'version'
 'with_hostmask'
 'with_netmask'
 'with_prefixlen']
>>> 

```