# 1. Quản lý version 


# 2. Thông báo Bảo trì hệ thống



# 3. Backup Database
https://soshace.com/2020/11/20/automated-postgresql-backups-with-nodejs-and-bash/
## 3.1. Backing up a postgres database
```
pg_dump -U cray -d my_database -f database-backup-04.09.20.tar -F t
pg_restore -cC -d t25_dev bootstrap.tar
```

## 3.2. Running bash commands in NodeJS
https://github.com/AryanChothani/Postgresql-Backup-Node-Cron


# 4. Migrate Database
pg_dump -U cray -d my_database -f database-backup-04.09.20.tar -F t