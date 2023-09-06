Just like Ansible, GoAT uses YAML files for inventory configuration. In fact, may of your Ansible Inventory files can be adjusted to work with GoAT. 

## Structure
Inventory files in GoAT have the following structure
```
all:                  # all is a special inventory group. Each and every host and/or host group should reside under "all"
  hosts:              # 'hosts' lets GoAT know that the dictionary entries to follow will be named hosts
    <hostname>:       # here you can identify a host you'd like to include in your inventory file. If you don't specify an "address" variable, GoAT will use this hostname to connect to your host
      vars:           # Here you can specify variables for this host such as: 'username', 'password', 'port', and 'address'
        <varname>: <value>
     ...

    # here's an example of a host we're calling 'mail_server' that GoAT will connect to using user 'Pete' password 'ilovesecurity' and address '192.168.30.33'
    mail_server:
      vars:
        username: Pete
        password: ilovesecurity
        address: 192.168.30.33

  children:             # 'children' lets GoAt know that the dictionary entires to follow will be host groups, much like the 'all' host group
    <hostgroup name>:   # here you can identify a group name for a list of hosts you'd like to include
      hosts:            # 'hosts' lets GoAT know that the dictionary entries to follow will be named hosts
        <hostname>:     # here you can identify a host you'd like to include in your inventory file. If you don't specify an "address" variable, GoAT will use this hostname to connect to your host
        vars:           # Here you can specify variables for this host such as: 'username', 'password', 'port', and 'address'
          <varname>: <value>
      ...
    vars:               # These variables will apply to all hosts within the host group. If a host shares the same variable as a hostgroup, the variable specified in the host's 'vars' section will take precedence!
      <varname>: <value>
...

vars:                   # variables in this section apply to all hosts in the inventory file. If a host shares the same variable as a hostgroup, the variable specified in the host's 'vars' section will take precedence!
  <varname>: <value>
```

## Examples
Here's a sample inventory file containing just a single host
```
all:
  hosts:
    mail_server:
      vars:
        username: Pete
        password: ilovesecurity
        address: 192.168.30.33
        port: 22
```

Here's a sample inventory file containing a single host group that has two hosts in it. The creds u:Pete p:ilovesecurity and port 22 will be used when connecting to both hosts mail_server1 and mail_server2
```
all:
  children:
    hosts: 
      mail_server1:
        vars:
          address: 192.168.30.33
      mail_server2:
        vars:
          address: 192.168.30.35
    vars:
      username: Pete
      password: ilovesecurity
      port: 22
```