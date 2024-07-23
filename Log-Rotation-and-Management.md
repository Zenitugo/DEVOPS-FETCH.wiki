## Log Rotation
In the install_devopsfetch.sh script, log rotation was configures to manage log files efficiently:

A log rotation configuration file called `devopsfetch` was created with the inputs below:
```
/var/log/devopsfetch.log {
    daily
    missingok
    rotate 7
    compress
    notifempty
    create 0640 root adm
    sharedscripts
    postrotate
        systemctl reload devopsfetch.service > /dev/null 2>/dev/null || true
    endscript
}
```

It was placed in the `/etc/logrotate.d/` directory

## Log Management

 