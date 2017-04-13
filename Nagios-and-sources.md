## Nagios ##
![](http://im.pcmag.com/pcmagus/photo/default/nagios-logo4_9mz1.jpg)

Nagios Core, is a free and open source computer-software application that monitors systems, networks and infrastructure. Nagios offers monitoring and alerting services for servers, switches, applications and services. It alerts users when things go wrong and alerts them a second time when the problem has been resolved.

Nagios Core is open source software licensed under the GNU GPL V2.
Currently it provides:

-Monitoring of network services (SMTP, POP3, HTTP, NNTP, ICMP, SNMP, FTP, SSH)
-Monitoring of host resources (processor load, disk usage, system logs) on a majority of network operating systems, including Microsoft Windows, using monitoring agents.
-Monitoring of any hardware (like probes for temperature, alarms, etc.) which have the ability to send collected data via a network to specifically written plugins
-Monitoring via remotely run scripts via Nagios Remote Plugin Executor
-Remote monitoring supported through SSH or SSL encrypted tunnels.
-A simple plugin design that allows users to easily develop their own service checks depending on needs, by using their tools of choice (shell scripts, C++, Perl, Ruby, Python, PHP, C#, etc.)
-Available data graphing plugins
-Parallelized service checks
-Flat-text formatted configuration files (integrates with many config editors)
-The ability to define network host using 'parent' hosts, allowing the detection of and distinction between hosts that are down or unreachable
-Contact notifications when service or host problems occur and get resolved (via e-mail, pager, SMS, or any user-defined method through plugin system)
-The ability to define event handlers to be run during service or host events for proactive problem resolution
-Automatic log file rotation
-Support for implementing redundant monitoring hosts
-Support for implementing performance data graphing
-Support for database backend (such as NDOUtils)
-An web-interface for viewing current network status, notifications, problem history, log files, etc.

## Sources ##

one of the most common sources to understand what is nagios is Wikipedia:
https://en.wikipedia.org/wiki/Nagios

other online sources to install and configure this open source application are:
https://www.digitalocean.com/community/tutorials/how-to-install-nagios-4-and-monitor-your-servers-on-centos-7
http://www.itzgeek.com/how-tos/linux/centos-how-tos/monitor-remote-machine-with-icinga-on-centos-7.html

also, if your goal is to become an expert on the configuration and implementation of this application the book NAGIOS 2nd edition system and network monitoring by Wolfgang Barth has everything refering to the application and more