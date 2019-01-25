## Usability.
The utility is designed to automate the work on VirtualBox virtual machines by performing a sequence of actions specified by the user.

When first started, "vmaker" creates the working directory .vmaker in the user's home directory ("~"), the directory contains the service files "vmaker" and the main configuration file "vmaker.ini".


"vmaker" works with user configuration files that must contain virtual machine objects and actions to be performed on them.

You can specify which configuration file to use "vmaker" using the "-c" key with the path to the file, if the "-c" key is not specified, then "vmaker" will try to use the standard configuration file "generated.ini".

Vmaker options:

```bash
$ vmaker -h
usage: vmaker [-h] [-c <path>] [-g] [--generate-from-path <path>]
              [--check-keyword <keyword_name>]

optional arguments:
  -h, --help                      show this help message and exit
  -c <path>                       specify configuration file
  -g                              generate default configuration file
  --generate-from-path <path>     generate configuration file with Virtual
                                  machines objects, based on names of
                                  specified directory.
  --check-keyword <keyword_name>  check target keyword
```

#### Examples:

- Run "vmaker" with the specified configuration file
```bash 
$ vmaker -с ~/config/vms_export.ini
```
----

- Generate a configuration file template (generated.ini) in the working directory ("~ / .vmaker")
```bash 
$ vmaker -g
```
----

- Generate a configuration file ("generated.ini") with virtual machine objects based on the directory names of the specified directory.
For example, we have 3 virtual machines in VirtualBox (ubuntu1604-amd64, altlinux8-amd64, centos7-x86), the directory with the files of virtual machines is on the path "~/VirtualBox"
```bash 
$ vmaker --generate-from-path ~/VirtualBox
```
A template will be generated:
```ini
[ubuntu1604-amd64]
type = vm
vm_name = ubuntu1604-amd64
 
[altlinux8-amd64]
type = vm
vm_name = altlinux8-amd64
 
[centos7-x86]
type = vm
vm_name = centos7-x86
```
----

- Checks Keyword for compliance with the requirements necessary for the correct operation of Keyword with "vmaker". (Used when creating Keywords.)
```bash 
$ vmaker --check-keyword vbox_stop
```
The output will be:
```bash
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]  -> Check for keyword:
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]     <module 'vmaker.keywords.vbox_stop' from '/home/amorokov/git/vmaker/vmaker/keywords/vbox_stop.pyc'>
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]  -> Check for a class <Keyword>:
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]     vmaker.keywords.vbox_stop.Keyword
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]  -> Check for entrypoint <main>:
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]     <unbound method Keyword.wrapper>
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]  -> Check for REQUIRED_CONFIG_ATTRS:
2019-01-25 19:46:18 [wx4k6] [Core]  [DEBUG]     ['vm_name']
2019-01-25 19:46:18 [wx4k6] [Core]  [SUCCESS]  -> Checking and loading keyword <vbox_stop>................OK
```
 