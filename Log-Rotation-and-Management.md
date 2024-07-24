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
    echo "---" | sudo tee -a "${LOG_FILE}"
    echo "${timestamp}: Running DevOpsFetch" | sudo tee -a "${LOG_FILE}"
    echo "${timestamp}: Ports" | sudo tee -a "${LOG_FILE}"
    /usr/local/bin/devopsfetch -p | sudo tee -a "${LOG_FILE}"
    echo "${timestamp}: Docker" | sudo tee -a "${LOG_FILE}"
    /usr/local/bin/devopsfetch -d | sudo tee -a "${LOG_FILE}"
    echo "${timestamp}: Nginx" | sudo tee -a "${LOG_FILE}"
    /usr/local/bin/devopsfetch -n | sudo tee -a "${LOG_FILE}"
    echo "${timestamp}: Users" | sudo tee -a "${LOG_FILE}"
    /usr/local/bin/devopsfetch -u | sudo tee -a "${LOG_FILE}"
    sleep 120  # Run every 2 minutes
done
EOF
```
**Note: You can set the time to your preferred time**

**To retrieve logs cd into the** `/var/log/deveopsfetch.log`. 


 