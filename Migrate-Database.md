# I. Yêu cầu 
  + Xử lý bài toán thông báo version của organization và version mới nhất
  + Xử lý bài toán bảo trì khi migrate database
    Có white list user cho phép tiếp tục truy cập
  + Migrate table structure đồng thời cùng migrate data
  + Chọn giải pháp migrate 1 hoặc nhiều tenant + đề xuất
  + Log version migrate + Quy tắc đặt version
  + Xử lý bài toán đảm bảo hệ thống hoạt động bình thường kể cả khi chưa nâng cấp version FE / BE

# II. Giải pháp
## 1. Kiểm tra thay đổi + thông báo version của organization 
### 1.1. Quản lý version - Đặt tên file migration theo version
=> KHi có version dạng *.0.0 là break change

Semantic Versioning (SemVer).

**Major** (Số đầu tiên): Tăng lên khi có thay đổi không tương thích ngược với phiên bản trước đó. Ví dụ: từ 1.0.0 lên 2.0.0.

**Minor** (Số giữa): Tăng lên khi có thay đổi hoặc bổ sung tính năng mà không làm hỏng tính tương thích ngược. Ví dụ: từ 1.0.0 lên 1.1.0.

**Patch** (Số cuối): Tăng lên khi có bản vá lỗi hoặc các sửa đổi nhỏ không làm thay đổi tính năng hoặc tương thích ngược. [Ví dụ: từ 1.0.0 lên 1.0.1]

**Dấu gạch ngang** (-): Để thêm thông tin về phiên bản trước khi phát hành chính thức, như alpha, beta. Ví dụ: 1.0.0-alpha.

**Ký tự đặc biệt** (+): Để thêm thông tin bổ sung, thường liên quan đến sửa đổi trong mã nguồn. [Ví dụ: 1.0.0+build123]


### 1.2. Kiểm tra thay đổi
```
  const migrationsDir = resolvePackagePath(
    '@backstage/plugin-orchestrator-be-backend',
    'migrations',
  );
  try {
    const resMigration = await knex.migrate.list({
      directory: migrationsDir,
    });
    console.log(resMigration)
    return resMigration
  } catch (error) {
    console.log(error)
  }
}
```

Kết quả
![image](https://github.com/user-attachments/assets/7de6048a-fe35-42af-b7ca-9e7d2911094e)


## 2. Thông báo Bảo trì hệ thống



## 3. Backup Database
https://soshace.com/2020/11/20/automated-postgresql-backups-with-nodejs-and-bash/
### 3.1. Backing up a postgres database
```
pg_dump -U cray -d my_database -f database-backup-04.09.20.tar -F t
pg_restore -cC -d t25_dev bootstrap.tar
```

### 3.2. Running bash commands in NodeJS
https://github.com/AryanChothani/Postgresql-Backup-Node-Cron


## 4. Migrate Database
pg_dump -U cray -d my_database -f database-backup-04.09.20.tar -F t
