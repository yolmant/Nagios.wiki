## Testing a Nagios plugin

Nagios contains plugins that allow us execute the monitoring and perform a specific check. The plugins are process command-line arguments that can be compiled or executable scripts. The way to execute a Nagios plugin is using the following command line     ./. 
This command line allows us to execute a plugin out of any script or independent. For example:    ./check_ping –H 192.168.2.1

One of the most important plugins is the check_icmp. It checks the connection with others computer using ping. This plugin will be used as a service check and host check. Though, the first test would be doing is:
    
     ./check_icmp –H <ip of the remote host>

## Design

working in a small network as I'm doing now. I placed my component in the current directory:

    ├── cgi.cfg
    ├── conf.d
    │   └── host1.cfg
    ├── nagios.cfg
    ├── nrpe.cfg
    ├── objects
    │   ├── commands.cfg
    │   ├── contacts.cfg
    │   ├── localhost.cfg
    │   ├── printer.cfg
    │   ├── switch.cfg
    │   ├── templates.cfg
    │   ├── timeperiods.cfg
    │   └── windows.cfg
    ├── passwd
    └── private
        └── resource.cfg
    3 directories, 14 files
 
for a large site. I would organize in diferent directories where each componet and object will have their own directory. for example:
    
    .
    ├── cgi.cfg
    ├── conf.d
    │   └── host1.cfg
    ├── nagios.cfg
    ├── Network
    │   ├── Bellevue
    │   │   ├── commands.cfg
    │   │   ├── Hosts
    │   │   │   ├── host1.cfg
    │   │   │   ├── host2.cfg
    │   │   │   └── host3.cfg
    │   │   ├── localhost.cfg
    │   │   ├── Printers
    │   │   │   ├── printer1.cfg
    │   │   │   ├── printer2.cfg
    │   │   │   └── printer3.cfg
    │   │   ├── Servers
    │   │   │   ├── dhcp-server.cfg
    │   │   │   ├── Ldap-server.cfg
    │   │   │   ├── nfs-server.cfg
    │   │   │   └── web-server.cfg
    │   │   └── Switches
    │   │       ├── switch1.cfg
    │   │       ├── switch2.cfg
    │   │       └── switch3.cfg
    │   └── Seattle
    │       ├── commands.cfg
    │       ├── Hosts
    │       │   ├── host1.cfg
    │       │   ├── host2.cfg
    │       │   └── host3.cfg
    │       ├── localhost.cfg
    │       ├── Printers
    │       │   ├── printer1.cfg
    │       │   ├── printer2.cfg
    │       │   └── printer3.cfg
    │       ├── Servers
    │       │   ├── dhcp-server.cfg
    │       │   ├── Ldap-server.cfg
    │       │   ├── nfs-server.cfg
    │       │   └── web-server.cfg
    │       └── Switches
    │           ├── switch1.cfg
    │           ├── switch2.cfg
    │           └── switch3.cfg
    ├── nrpe.cfg
    ├── objects
    │   ├── commands.cfg
    │   ├── contacts.cfg
    │   ├── localhost.cfg
    │   ├── printer.cfg
    │   ├── switch.cfg
    │   ├── templates.cfg
    │   ├── timeperiods.cfg
    │   └── windows.cfg
    ├── passwd
    └── private
        └── resource.cfg
