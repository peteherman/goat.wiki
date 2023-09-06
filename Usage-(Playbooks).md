Once you've installed/built GoAT and you've created your first Inventory file, you can begin performing automated tasks at scale using Playbooks. A Playbook is a collection of "Tasks" to be executed sequentially on sets of hosts within your inventory file.
Playbooks are written in YAML and should resemble Ansible playbooks.

## Structure
All playbooks should have the following structure:
```
name: <name>          # A name to give to this playbook
hosts:                # Here you can specify a list of hosts, or host groups from your inventory on which the Tasks in this playbook will execute
  - <host>
  - <hostgroup>
tasks:                # Here you can define a list of tasks that will run sequentially (from top to bottom) on the hosts you've specified above

  - name: <task name>    # the name for a given task, this will be displayed in the output of the playbook
    cmd: <command>       # the command you'd like to execute on the host (e.g. `whoami` or `cat /etc/os-release`)

...

```
That's it! Now here are a few examples

## Examples
Here's a playbook named 'users' containing a single task named "tell me who I am" this task will run on "all" hosts in the provided inventory file.
```
name: users
hosts:
  - all
tasks:
  - name: tell me who I am
    cmd: whoami
```

Here's a playbook named 'interfaces and routes' containing a two tasks. These tasks will run on hosts/hostgroups mail_servers & jumpbox
```
name: users
hosts:
  - mail_servers
  - jumpbox
tasks:
  - name: Get interfaces
    cmd: ip a
  - name: Get routes
    cmd: ip route
```

## Running a Playbook
Assuming you have a working installation of GoAT and it has been added to your PATH environment variable. Use the following
command to run a playbook with a given inventory file:

`goat --inventory [path to inventory file] [path to playbook file]`

for example

`goat --inventory ./myinventories/inventory.yaml ./playbooks/restart-servers.yaml`

