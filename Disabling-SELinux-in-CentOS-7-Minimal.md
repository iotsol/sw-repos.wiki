Before we can install Sentora we will need to disable SELinux in CentOS. SELinux is enabled by default in CentOS and can be modified by editing the configuration file located at /etc/selinux/config.

I prefer using nano as my text editor. An alternative editor is vim, but if you are not familiar with it, it has a bit of a learning curve to using it. So lets get started and install nano: `yum install nano`

To edit the config file run the following command in the terminal: `nano /etc/selinux/config`

The file will look something like the code below. You will notice that the highlighted text in read, SELINUX=permissive, this is the configuration we need to change. There are three options we can use, enforcing, permissive, and disabled. We want to use **disabled**. Replace the word permissive with disabled. To save your changes press Ctrl + x, then y, then enter.

    # This file controls the state of SELinux on the system.
    # SELINUX= can take one of these three values:
    # enforcing - SELinux security policy is enforced.
    # permissive - SELinux prints warnings instead of enforcing.
    # disabled - SELinux is fully disabled.
    SELINUX=permissive
    # SELINUXTYPE= can take one of three two values:
    # targeted - Targeted process are protected,
    # minimum - Modificatin of targeted policy. Only selected processes are protected
    # mls - Multi Level Security protection.
    SELINUXTYPE=targeted


After you change the configuration file, you will need to reboot your server for the changes to take effect. Reboot the server by issuing the command: **reboot**

After you have rebooted and logged back in you can check the status of SELinux. It should be disabled at this point. To check the status issue the command: **sestatus**

Reference: https://lecturesnippets.com/lesson/disabling-selinux-in-centos-7-minimal/