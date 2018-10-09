# Python code to automate Cisco IOS CLI

Currently my code supports bgp and interface configuration automation.

## Pre-requisites:
1) Python 2.7
2) netmiko library

### Code:

` #!/usr/bin/env python`
  
 `from datetime import datetime`
 `from netmiko import ConnectHandler`
 `import time`

 `#def net_connect(device_ip):`

 `def iface_config(interface_info, iface_ip):`
     `interface_config = ['int ' + interface_info, 'ip address ' + iface_ip + ' 255.255.255.0', 'no sh']`
     `return interface_config`

 `def bgp_config(as_num, nei_ip, rem_as):`
     `bgp_cmd = ['router bgp ' + as_num, 'neighbor ' + nei_ip + ' remote-as ' + rem_as, 'no auto-summary']`
     `return bgp_cmd`

 `def check_bgp(net_connect):`
     `bgp_check = net_connect.send_command("show run | sec bgp")`
     `return 'bgp' in bgp_check`


 `def main():`
       
        `routers = {"R1" : "192.168.0.25", "R2" : "192.168.0.26", "R3" : "192.168.0.27", "R4" : "192.168.0.28", "R5": "192.168.0.29"}`
        `device = raw_input("Enter Device Hostname to Configure: ")`
        `address = routers[device]`

        `net_connect = ConnectHandler(device_type = 'cisco_ios', ip = address, username = 'cisco', password = 'cisco')`

        `dev_int = net_connect.send_command("show ip int br")`
        `print dev_int`

 `#####################################################`
 `#                                                   #`
 `#               Configuring Interfaces              #`
 `#                                                   #                                     `
 `#####################################################`

        `intq1 = raw_input("Do you want to configure any Interfaces? \n Enter Yes or No: ")`
        `if intq1 == 'yes':`
             `while intq1 == 'yes':`
                 `eth = raw_input("Enter Interface: ")`
                 `int_address = raw_input("Enter IP address: ")`
                 `int_config = iface_config(eth, int_address)`
                 `net_connect.send_config_set(int_config)`
                 `int_query = raw_input('Do you want to configure any other Interfaces? \n Enter Yes or No: ')`
                 `if int_query == 'yes':`
                         `continue`
                 `else:`
                         `print ('No more interfaces to configure.')`
                         `break`
        `else:`
             `print ('Lets continue with the rest of the config')`

 `#####################################################`
 `#                                                   #`
 `#               Configuring BGP                     #`
 `#                                                   #                                     `
 `#####################################################`

        `bgpq1 = raw_input("Do you want to configure BGP? \n Enter Yes or No: ")`
        `if bgpq1 == 'yes':`
             `asnumber = raw_input("Enter AS Number: ")`
             `print ("Configuring BGP")`
             `while bgpq1 == 'yes':`
                     `nei = raw_input("Enter Neighnor IP address: ")`
                     `remas = raw_input("Enter remote AS: ")`
                     `bgp = bgp_config(asnumber, nei, remas)`
                     `net_connect.send_config_set(bgp)`
                     `query = raw_input("Given details are configured.\n Do you want to configure anything else?\n Enter yes or no: ")`
                     `if query == 'yes':`
                             `continue`
                     `else:`
                         `print ("Configured BGP successfully")`
                         `break`
        `else:`
            `print ("No config changes to make")`
        `output = net_connect.send_command("show ip int br")`
        `print output`
        `output = net_connect.send_command("show run | sec bgp")`
        `print output`
        `if check_bgp(net_connect):`
             `print "BGP is currently configured"`
        `else:`
             `print "No BGP"`

 `if __name__ == "__main__":`
     `main()`

