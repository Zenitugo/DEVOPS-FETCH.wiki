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

## Log Management and Retrieval 
To always view my logs, a monitoring script was configured to be created in the install_devopsfetch.sh script with the code below
```
LOG_FILE="/var/log/devopsfetch.log"

while true; do
    timestamp=$(date "+%Y-%m-%d %H:%M:%S")
    echo "$timestamp: Running DevOpsFetch" >> $LOG_FILE
    echo "$timestamp: Ports" >> $LOG_FILE
    /usr/local/bin/devopsfetch -p >> $LOG_FILE
    echo "$timestamp: Docker" >> $LOG_FILE
    /usr/local/bin/devopsfetch -d >> $LOG_FILE
    echo "$timestamp: Nginx" >> $LOG_FILE
    /usr/local/bin/devopsfetch -n >> $LOG_FILE
    echo "$timestamp: Users" >> $LOG_FILE
    /usr/local/bin/devopsfetch -u >> $LOG_FILE
    echo "---" >> $LOG_FILE
    sleep 300  # Run every 5 minutes
done
EOF
```
**Note: You can set the time to your preferred time**

**To retrieve logs cd into the** `/var/log/deveopsfetch.log`. 


 