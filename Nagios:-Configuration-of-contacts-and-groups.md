To configure the contacts you must go to the file /etc/nagios/object/contacts.cfg. then you are able to add or modify the file contacts. you can do this using the next template and parameters:

    define contact{
            contact_name  
            use                            
            alias                           
            email                                   
            pager
            service_notification_period      
            service_notification_options      
            service_notification_commands     
            host_notification_period          
            host_notification_options         
            host_notification_commands        
            }

One example of this is the next configuration:

    define contact{
            contact_name                    nagiosadmin             ; Short name of user
            use                             generic-contact         ; Inherit default values from generic-contact template 
    (defined above)
            alias                           Nagios Admin            ; Full name of user
            email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******
            pager                           ***-***-****
            service_notification_period       24x7
            service_notification_options      w,u,c,r,f,s
            service_notification_commands     notify-service-by-email
            host_notification_period          24x7
            host_notification_options         d,u,r,f,s
            host_notification_commands        notify-host-by-email
            }
    define contact{
            contact_name                    lowpriority
            use                             generic-contact
            alias                           low priority
            email                           ***********@gmail.com
            pager                           ***-***-****
            service_notification_period       24x7
            service_notification_options      w,u,c,r,f,s
            service_notification_commands     notify-service-by-email
            host_notification_period          24x7
            host_notification_options         d,u,r,f,s
            host_notification_commands        notify-host-by-email
            }
    define contact{
            contact_name                    mediumpriority
            use                             generic-contact
            alias                           medium priority
            email                           ***********8@tmomail.net
            pager                           ***-***-****
            service_notification_period       24x7
            service_notification_options      w,u,c,r,f,s
            service_notification_commands     notify-service-by-email
            host_notification_period          24x7
            host_notification_options         d,u,r,f,s
            host_notification_commands        notify-host-by-email
            }
    define contact{
            contact_name                    highpriority
            use                             generic-contact
            alias                           high priority
            email                           ***********@tmomail.net
            pager                           ***-***-****
            service_notification_period       24x7
            service_notification_options      w,u,c,r,f,s
            service_notification_commands     notify-service-by-email
            host_notification_period          24x7
            host_notification_options         d,u,r,f,s
            host_notification_commands        notify-host-by-email
            }

after add or modify the contact, you are allow to add groups of contacts in the same file using the next parameters:

    define contactgroup{
            contactgroup_name       
            alias                   
            members                 
            }

for example. my configuration:

    define contactgroup{
            contactgroup_name       admins
            alias                   Nagios Administrators
            members                 nagiosadmin
            }
    define contactgroup{
            contactgroup_name       high
            alias                   High Priority Alerts
            members                 highpriority
            }
    define contactgroup{
            contactgroup_name       medium
            alias                   Medium Priority Alerts
            members                 mediumpriority
            }
    define contactgroup{
            contactgroup_name       low
            alias                   Low Priority Alerts
            members                 lowpriority
            }

finally, you have to add the contacts or contact groups to the file where you define the host or client. follow the example below:

    #define host
    define host {
            use             linux-server
            host_name       client-test
            alias           client-test
            address         10.128.0.3
            contact         high_priority,medium_priority,low_priority
            contact_groups  high,medium,low
            }      
