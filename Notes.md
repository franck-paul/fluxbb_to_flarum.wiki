# MariaDB configuration

Add a my.cnf file in /etc/mysql/conf.d, aka ./docker/mariadb/conf.d with:

```
[mysqld]

# network
connect_timeout = 600
wait_timeout = 86400
max_connections = 100000
max_allowed_packet = 512M
max_connect_errors = 1000
```

