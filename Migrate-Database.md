# 1. Quản lý version 
Semantic Versioning (SemVer).
**Major** (Số đầu tiên): Tăng lên khi có thay đổi không tương thích ngược với phiên bản trước đó. Ví dụ: từ 1.0.0 lên 2.0.0.

**Minor** (Số giữa): Tăng lên khi có thay đổi hoặc bổ sung tính năng mà không làm hỏng tính tương thích ngược. Ví dụ: từ 1.0.0 lên 1.1.0.

**Patch** (Số cuối): Tăng lên khi có bản vá lỗi hoặc các sửa đổi nhỏ không làm thay đổi tính năng hoặc tương thích ngược. [Ví dụ: từ 1.0.0 lên 1.0.1]

**Dấu gạch ngang** (-): Để thêm thông tin về phiên bản trước khi phát hành chính thức, như alpha, beta. Ví dụ: 1.0.0-alpha.

**Ký tự đặc biệt** (+): Để thêm thông tin bổ sung, thường liên quan đến sửa đổi trong mã nguồn. [Ví dụ: 1.0.0+build123]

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
