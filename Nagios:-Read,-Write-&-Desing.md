## Testing a Nagios plugin

Nagios contains plugins that allow us execute the monitoring and perform a specific check. The plugins are process command-line arguments that can be compiled or executable scripts. The way to execute a Nagios plugin is using the following command line     ./. 
This command line allows us to execute a plugin out of any script or independent. For example:    ./check_ping –H 192.168.2.1

One of the most important plugins is the check_icmp. It checks the connection with others computer using ping. This plugin will be used as a service check and host check. Though, the first test would be doing is:
    
     ./check_icmp –H <ip of the remote host>
