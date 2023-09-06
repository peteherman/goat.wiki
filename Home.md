Welcome to the GoAT wiki!

View the following pages to get started with GoAT:

- [Installation / Building from Source](https://github.com/peteherman/goat/wiki/Installation---Building-From-Source)
- [Configuration (Inventory files)](https://github.com/peteherman/goat/wiki/Configuration-(Inventory-Files))
- [Usage (Playbooks)](https://github.com/peteherman/goat/wiki/Usage-(Playbooks))

GoAT still very much in its infancy and will be developed (contributors'/maintainers' time permitting). Here are some features
I'm looking to add in the next release(s):
- SSH Key Authentication
  - Currently, only password authentication is used for SSH connections with hosts. I'd like to add the ability to specify a path to an SSH keyfile in an inventory file
- sudo Enablement
  - Currently, users can execute sudo commands if they authenticate as root, or if they pass the sudo command to sudo via stdin (echo "<sudo password> | sudo -S <command>" I'd like to add an ansible-like "enable" feature that will allow users to specify commands that will require execution as a privileged/alternate user and give users a means to provide a passphrase for this user
- Testing on Windows
  - All testing has been done using linux hosts. Windows hosts should be included to ensure full coverage for sysadmin needs
- Concurrent Task Execution
  - Tasks are run one at a time, one host at a time. Go's concurrency/parallelisms features should be leveraged to allow for execution of a single task on multiple hosts in parallel

Have an idea for what should be added in the next release? Open an issue and I'd be happy to discuss it with you!

