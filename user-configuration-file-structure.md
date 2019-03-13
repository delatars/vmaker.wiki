The user configuration file is based on four section types:

**vm** - a virtual machine over which a user-defined set of keywords will be performed.

**group** - A group is designed to combine several virtual machines into a group in order to use group parameters.

**aliases** - aliases are intended to combine several keywords into one.

**executions** - executions are designed to allow the use of specified commands or scripts as keywords

### vm.

The virtual machine object is designed to perform a sequence of actions on a single virtual machine.

To create a virtual machine object, you need to create a section with an arbitrary name and assign it the type "vm".

Section must have a mandatory parameter "actions"
```ini 
[debian9-x86]
type = vm
actions = keyword_1, keyword_2, keyword_3, ... 
```

The section could contain a set of parameters necessary for the work of the keywords specified in the parameter "actions".

example configuration file for turning on and off a virtual machine named "debian9-x86":

```ini 
[debian9-x86]
; Set that this section has type vm
type = vm
; Actions that will be perfomed on this Virtual Machine
actions = vbox_start, vbox_stop
; Set the parameter used by Keywords: vbox_start, vbox_stop
vm_name = debian9-x86
``` 

### group.

If you have a several virtual machines with the same parameters, so as not to set the same parameters for each virtual machine, you can combine them into one group and set parameters for the whole group at once.

To create a group object, you need to create a section with an arbitrary name and assign it the type "group".
```ini 
[rpm_vm]
type = group 
```

To add a virtual machine object to a group, you need to assign the name of the desired group to the "group" parameter.
```ini 
[centos7]
type = vm
actions = vbox_start, vbox_stop
group = rpm_vm
```

Parameters inherited from the group have a lower priority.

Example of using groups:

```ini 
[rhel7-amd64]
type = vm
; The virtual machine is assigned to the "rpm" group, some parameters is defined in the group.
group = rpm
vm_name = rhel7-amd64
 
[centos7-amd64]
type = vm
group = rpm
vm_name = centos7-amd64

[fedora27-amd64]
type = vm
; The virtual machine is assigned to the "rpm" group, some parameters is defined in the group.
group = rpm
vm_name = fedora27-amd64
; For this virtual machine, the 'execute_command' parameter defined in the group will be ignored because it has a lower priority.
execute_command = dnf install -y curl
  
[rpm]
; Set that this section has type group
type = group
; Actions to be performed for a group of virtual machines
actions = vbox_start, execute_command, vbox_stop
; Set the parameters used by Keywords: execute_command, port_forwarding
execute_command = yum install -y curl
forwarding_ports = manage:auto
credentials = root:root
management_type = ssh
```

### aliases

If you have a frequently repeated sequence of actions, then you can combine them into one action and use a shorter recording option.
Example: "reboot = vbox_stop, vbox_start" we created a "reboot" alias that consists of 2 actions.

To create an aliases object, you need to create a section with an arbitrary name and assign it the type "aliases".
```ini 
[aliases]
type = aliases
```

Aliases can be assigned to specific groups and they will be available only to the assigned group.

Example of creating aliases:
```ini 
[centos7-amd64]
type = vm
group = linux
; use global alias
actions = reboot
vm_name = centos7-amd64

[fedora27-amd64]
type = vm
group = fedora
; Use group alias
actions = reboot_and_revert
vm_name = fedora27-amd64
 
[fedora_aliases]
; Create aliases for "fedora" group use only
type = aliases
group = fedora
reboot_and_revert = vbox_stop, restore_base_snapshot, vbox_start

[aliases]
; Create aliases for use by all objects
type = aliases
reboot = vbox_stop, vbox_start
```

### executions

If you have a lot of different commands and scripts that need to be executed in a virtual machine, then you can declare them in a special type "executions".

To create an executions object, you need to create a section with an arbitrary name and assign it the type "executions".

Format of the specified actions:

name = exec:command(where "command" - executable command)
name = script:shell:path(where "shell" - interpreter or path to the interpreter binary with which the script will be executed, "path" - the path to the script on the local machine)

After you have specified the necessary parameters of the executed commands or scripts in this section, you can use them as usual keywords, to building the necessary execution sequence from them in the "actions" parameter.

The parameters specified in this section use "execute_command" or "execute_script" keyword calls, depending on the specified value:

- exec: "execute_command" keyword will be invoked
- script: "execute_script" keyword will be invoked
- if nothing is specified, then keyword "execute_command" will be invoked.

```ini 
[fedora27-amd64]
type = vm
actions = port_forwarding, vbox_start, command1, command2, script1, script2, script3, vbox_stop
vm_name = fedora27-amd64
forwarding_ports = manage:auto
credentials = root:root
management_type = ssh
 
[commands_and_scripts]
type = execution
script1 = script:python:/home/user/test.py
script2 = script:bash:/home/user/test.sh
script3 = script:/usr/bin/perl:/home/user/test.pl
command1 = exec:mkdir /home/user/test
command2 = exec:chmod 777 /home/user/test
```
