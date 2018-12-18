Sources are independent modules that can read data from a type.

Currently supported sources are :

- MySQL Query
- MySQL CDC
- PostgresSQL Query
- PostgresSQL CDC
- MSSQL Query (alpha)
- tail file (alpha)
- Syslog (alpha)

## MySQL Query

MySQL Query use JDBC driver to connect.

Parameter to set:
```
host          database IP or public hostname
port          database port
user          replication user
password      password of replication user
```

User must have this right:
```
SELECT
```

## MySQL CDC

MySQL CDC is use to determine (and track) the data that has changed.

currently, MySQL 5.5+ binlog is supported.

Parameter to set:
```
host          database IP or public hostname
port          database port
user          replication user
password      password of replication user
slave_id      you must use the server-id option to establish a unique replication ID in the range from 1 to 232 − 1.
old_value     set true if you want old value in events
```

User must have this right:
```
SELECT
REPLICATION CLIENT
REPLICATION SLAVE
```

For Example:
```
CREATE USER 'test'@'localhost' IDENTIFIED BY 'password';
CREATE USER 'test'@'%' IDENTIFIED BY 'password';

create database test;

GRANT SELECT ON *.* TO 'test'@'localhost';
GRANT SELECT ON *.* TO 'test'@'%';
GRANT REPLICATION CLIENT ON *.* TO 'test'@'localhost';
GRANT REPLICATION CLIENT ON *.* TO 'test'@'%';
GRANT REPLICATION SLAVE ON *.* TO 'test'@'localhost';
GRANT REPLICATION SLAVE ON *.* TO 'test'@'%';

FLUSH PRIVILEGES;
```

Check in your mysql.cnf file this following line are set and uncomment:
```
bind-address            = 0.0.0.0
server-id               = 1
log_bin                 = /var/log/mysql/mysql-bin.log
binlog_format 			= ROW
```
## PostgresSQL Query

## PostgresSQL CDC

## MSSQL Query (alpha)
## tail file (alpha)
## Syslog (alpha)