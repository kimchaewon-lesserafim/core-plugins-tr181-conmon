# tr181-conmon

The conmon plugin is used to monitor the connection state of the given interfaces.

# Connection monitor plugin
[[_TOC_]]

## Compile and install

```
make
sudo make install
```

## Run test

```
make test
```

## Run plugin inside a Ambiorix Docker container

Refer to the Ambiorix tutorials for the steps to launch the Ambiorix Docker container.

### Compile/install dependencies: (make + sudo make install)

 * libamxb
 * libamxc
 * libamxd
 * libamxm
 * libamxo
 * libamxp
 * libamxrt
 * libdiscoping
 * libnetmodel
 * libsahtrace

### Run dependencies

 * amxrt
 * libamxc
 * libamxd
 * libamxm
 * libamxo
 * libamxp
 * libamxrt
 * libdiscoping
 * libnetmodel
 * libsahtrace
 * mod-dmext

### DataModel dependencies

 * NetModel
 * NetDev
 * Logical
 * DHCPv4Client
 * DHCPv6Client

### Activate conmon plugin
```
/etc/init.d/tr181-conmon start
```

## Useful information

### Connection issues
Interfaces are monitored for specific connection issues:
- Interface down (or not connected)
- No IP
- No (valid) route
- IP/Type specific

### IP/Type specific Monitors

#### ARP
ARP (Address Resolution Protocol) will monitor the IPv4 connection.

#### ND
ND (Neighbor Discovery Protocol) will monitor the IPv6 connection.

### Modules

#### mod-discoping
This mod will use libdiscoping to implement the "Type" specific monitors.

##### DHCP restart
Upon detecting a connection issue. The mod-discoping module will try to restart
the relevant dhcp client in an attempt to reestablish a working connection.
