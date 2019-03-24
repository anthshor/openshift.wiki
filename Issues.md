The Error
```
2019-03-16 23:31:35,567 p=1638 u=root |  An exception occurred during task execution. To see the full traceback, use -vvv. The error was: OSError: [Errno 2] No such file or directory
2019-03-16 23:31:35,567 p=1638 u=root |  fatal: [master.zoomer]: FAILED! => {"changed": false, "module_stderr": "Traceback (most recent call last):\n  File \"/root/.ansible/tmp/ansible-tmp-1552732295.23-35309340328644/AnsiballZ_repoquery.py\", line 113, in <module>\n    _ansiballz_main()\n  File \"/root/.ansible/tmp/ansible-tmp-1552732295.23-35309340328644/AnsiballZ_repoquery.py\", line 105, in _ansiballz_main\n    invoke_module(zipped_mod, temp_path, ANSIBALLZ_PARAMS)\n  File \"/root/.ansible/tmp/ansible-tmp-1552732295.23-35309340328644/AnsiballZ_repoquery.py\", line 48, in invoke_module\n    imp.load_module('__main__', mod, module, MOD_DESC)\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 642, in <module>\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 632, in main\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 588, in run_ansible\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 547, in repoquery\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 385, in _repoquery_cmd\n  File \"/tmp/ansible_repoquery_payload_AIy4KN/__main__.py\", line 356, in _run\n  File \"/usr/lib64/python2.7/subprocess.py\", line 711, in __init__\n    errread, errwrite)\n  File \"/usr/lib64/python2.7/subprocess.py\", line 1327, in _execute_child\n    raise child_exception\nOSError: [Errno 2] No such file or directory\n", "module_stdout": "", "msg": "MODULE FAILURE\nSee stdout/stderr for the exact error", "rc": 1}
2019-03-16 23:31:35,569 p=1638 u=root |  PLAY RECAP *******************************************************************************************************************************************
2019-03-16 23:31:35,570 p=1638 u=root |  localhost                  : ok=12   changed=0    unreachable=0    failed=0   
2019-03-16 23:31:35,570 p=1638 u=root |  master.zoomer              : ok=27   changed=2    unreachable=0    failed=1   
2019-03-16 23:31:35,570 p=1638 u=root |  node1.zoomer               : ok=16   changed=2    unreachable=0    failed=0   
2019-03-16 23:31:35,570 p=1638 u=root |  INSTALLER STATUS *************************************************************************************************************************************
2019-03-16 23:31:35,576 p=1638 u=root |  Initialization             : In Progress (0:00:13)
[root@master ~]# vi /usr/share/ansible/openshift-ansible/roles/openshift_version/tasks/check_available_rpms.yml
```

What caused this?
- error running the ansible repoquery module?
- missing packages?


https://github.com/openshift/openshift-ansible/issues/6560

Reference:
https://github.com/openshift/openshift-ansible
mentions problems with ansible 2.7

Install ansible-2.6.5 and try again

```
2019-03-18 21:01:12,644 p=22349 u=root |  fatal: [master.zoomer]: FAILED! => {"changed": false, "module_stderr": "Traceback (most recent call last):\n  File \"/root/.ansible/tmp/ansible-tmp-1552896072.31-194635732757033/AnsiballZ_repoquery.py\", line 113, in <module>\n    _ansiballz_main()\n  File \"/root/.ansible/tmp/ansible-tmp-1552896072.31-194635732757033/AnsiballZ_repoquery.py\", line 105, in _ansiballz_main\n    invoke_module(zipped_mod, temp_path, ANSIBALLZ_PARAMS)\n  File \"/root/.ansible/tmp/ansible-tmp-1552896072.31-194635732757033/AnsiballZ_repoquery.py\", line 48, in invoke_module\n    imp.load_module('__main__', mod, module, MOD_DESC)\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 642, in <module>\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 632, in main\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 588, in run_ansible\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 547, in repoquery\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 385, in _repoquery_cmd\n  File \"/tmp/ansible_repoquery_payload_QVjrDr/__main__.py\", line 356, in _run\n  File \"/usr/lib64/python2.7/subprocess.py\", line 711, in __init__\n    errread, errwrite)\n  File \"/usr/lib64/python2.7/subprocess.py\", line 1327, in _execute_child\n    raise child_exception\nOSError: [Errno 2] No such file or directory\n", "module_stdout": "", "msg": "MODULE FAILURE\nSee stdout/stderr for the exact error", "rc": 1}
```

Tried with 3.11 Same error. Must be a step I'm missing?


Installation process changed for 3.9 

Now able to run installer but fails after restarting NetworkManager as it breaks DNSMASQ. Unable to download packages

Is DNSMASQ required as part of the pre-install?