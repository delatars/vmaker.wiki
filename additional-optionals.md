Additional optional parameters that can be used for "vm" and "group" objects:

**alert** - sends a notification to the specified email, about the results of executed actions on the virtual machines. (Requires predefined settings for connecting to the smtp server in vmaker.ini)

You can also specify multiple recipients by separating them with a comma.

```ini 
[fedora27-amd64]
type = vm
actions = vbox_stop, vbox_start
vm_name = fedora27-amd64
alert = user1@test.com, user2@test.com
```
email subject will be:
```
[vmaker]: Success
```

**alert_description** - The parameter in which you can specify a brief description of the task being performed, this description will be displayed in the subject of the notification email.

```ini 
[fedora27-amd64]
type = vm
actions = vbox_stop, vbox_start
vm_name = fedora27-amd64
alert = user1@drweb.com
alert_description = reboot virtual machine
```
email subject will be:
```
[vmaker][reboot virtual machine]: Success
```

