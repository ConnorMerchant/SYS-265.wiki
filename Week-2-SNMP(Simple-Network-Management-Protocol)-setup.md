This week I set up an SNMP(Simple Network Management Protocol) server
It was set up using pfsense in the web browser. it was enabled on the firewall.
    Important things in the setup was the port set to 161 setting your community string and switching the bind interfaces to LAN
then restart snmp service there is a little button near the top of the page to do it
next you need to install snmp on your clients nmon is the one i used for this lab as the setup
for linux you need to do it in cli using yum and installing it 
windows you can do it on server manager with tools and features
the menus for windows is easy to navigate on linux just remember to open the ports if you need to and restart the walls when changes are made
for some windows you might need to enable remote computer management 
force a powershell and then set a firewall group to allow it
once this is good then go into management and set the security to allow your community in this case it was SYS265
click it to accept snmp packets from the host that has snmp set up on it in this case nmon02-connor then restart the service

This week i also looked into 

NXdomain which is an error

forcing commands in powershell

looking into ports that are useful
