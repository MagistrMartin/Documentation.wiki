# Server

All the frontend and backend applications are hosted on the same VPS. Every service runs in its own Docker container. The Eureka server, which contains information about the stats of all the running services registered to the discovery server, can be accessed by following the link [http://eureka.magistrmartin.cz/](http://eureka.magistrmartin.cz/). 

The server can be accessed via SSH and runs on Ubuntu 20.04 LTS. As a proxy server [NGINX](https://nginx.org/en/) is used.

# Database & file storage

All the services use a MySQL database, which runs on the same server as the services. The file storage is also on the same server, but it is planned to migrate to an external storage system soon. All the files are accessible via FTP, SFTP, and FTPS. The new storage will also support an NFS connection.

The databases are automatically backed up every day using the following script. 

```sh
#!/bin/bash

# MySQL database credentials
username=...
password=...
databases=(...)

# Backup directory
backup_dir="/root/backup/mysql"

# Date format for backup file
date=$(date +%Y%m%d%H%M%S)

# Calculate date one week ago
one_week_ago=$(date -d "1 week ago" +%Y%m%d%H%M%S)

# Loop through each database and perform backup
for database_name in "${databases[@]}"; do
    # Backup filename
    backup_file="$backup_dir/$database_name-$date.sql"

    # MySQL dump command
    mysqldump -u$username $database_name > $backup_file

    # Check if the backup was successful
    if [ $? -eq 0 ]; then
        echo "Backup successful: $backup_file"
    else
        echo "Backup failed for database: $database_name"
    fi
done

# Delete backups older than a week
find $backup_dir -type f -name "*.sql" -mtime +7 -delete
```

All the backups are stored on the same server. Also the snapshot of the whole server is automatically done every few days by the VPS provider.

# CI & CD

All the websites and services have set GitHub actions for automatic publication after each commit/merge to the master. For the front end, the whole publish script is defined in GitHub action. For the backend, all the services are first published to the [DockerHub](https://hub.docker.com/) using GitHub action and then downloaded to the server with the following script

```sh
#!/bin/sh
docker pull <dockerhub id>
docker stop <service name>
docker system prune -f
docker run -d --name=<service name> --restart=always -p <PORT>:<PORT> <dockerhub id>
```

# Scheduled actions

All the scheduled actions are done so that the API offers an endpoint to perform specific actions. This endpoint is then periodically called using CRON defined on the server at desired times.  

# Mails

The emails are sent using an SMTP server hosted on [Savana cz](https://www.savana.cz/).
