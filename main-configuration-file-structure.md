When you first start "vmaker", the main configuration file vmaker.ini will be automatically generated in the working directory(~/.vmaker)

Default options:
```ini
[General]
; List of enabled keywords, you can create your keyword, put it to the keywords dir and enabling it here.
; Examples:
;   enabled_keywords = keyword1, keyword2 - enable only 'keyword1' and 'keyword2'
;   enabled_keywords = all - enable all keywords in keywords dir
;   enabled_keywords = all!(keyword1, keyword2) - enable all keywords in keywords dir except 'keyword1' and 'keyword2'
enabled_keywords = all!(test)
; Global parameter (in minutes) to the end of which keyword process will be terminated.
;   You can specify your own "timeout" parameter for each action in vm, like <action>_timeout = 10
;   Example: vbox_start_timeout = 5
timeout = 20
; Specify path to output log
log = %s
; Enable/Disable debug prints
debug = false
; Url to your vagrant server
;vagrant_server_url = "http:\\localhost"

; Email notifications connection settings
;smtp_server = 
;smtp_port = 
; Authentication
;smtp_user = 
;smtp_pass = 

; You can specify cluster connection settings here to use it in keywords
;  Or you may use separate configuration file to keep cluster settings
;[openstack_cluster1]
;auth_url=https://localhost:5000/v3
;username=root
;password=toor
;project_name=project1
;user_domain_id=default
;project_domain_id=default
;ca_cert=/etc/ssl/certs/localhost.pem
```

**enabled_keywords** - The list of Keywords with which will work "vmaker". (default value = all)

May have the following values:

- enabled_keywords = all - uses all the Keywords that are in the "keywords" directory of the "vmaker" package, excepts the Keyword template(_keyword_template.py).
- enabled_keywords = all!(vbox_start, vbox_stop) - uses all the Keywords that are in the "keywords" directory of the "vmaker" package, excepts the Keywords "vbox_start", "vbox_stop" and the Keyword template(_keyword_template.py).
- enabled_keywords = vbox_start, vbox_stop, update_os - uses only 3 Keywords "vbox_start", "vbox_stop" and "update_os".

**timeout** - global parameter that sets a time limit for keyword execution, after which the keyword will be terminated. (time sets in minutes, default value = 20)

In the user configuration file, you can specify the execution time for each Keyword and each VirtualMachine by adding the Keyword name in front of the "_timeout" parameter. (<Keyword_name>_timeout)

Example: vbox_start_timeout = 5
```ini
[debian9-x86]
type = vm
actions = vbox_start
vm_name = debian9-x86
vbox_start_timeout = 5
```

**log** - Log file location (default value: ~/.vmaker/stdout.log)

**debug** - enable debug messages. (default value: false)

**vagrant_server_url** - Web address of the Vagrant server (used for keyword "vagrant_export", default value: "http:\\localhost")

The following Settings used for connecting to the smtp server to send email notifications

**smtp_server** - smtp server address

**smtp_port** - smtp server port (default value: smtp_port = 25)

**smtp_mail_from** - email address on behalf of which to send notifications (default value: reports@vmaker.com)

**smtp_user** - smtp server user (if smtp authorization is required)

**smtp_pass** - smtp server password (if smtp authorization is required)

Note: Also in the main configuration file there may be settings for connecting to openstack clusters.(used for keywords that work with openstack)