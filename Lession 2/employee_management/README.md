# Chạy project Employee Management

## Khởi động database

Đầu tiên, truy cập vào thư mục `docker`:

```powershell
cd docker
```

Chạy lệnh:

```powershell
docker compose up -d --build
```

Sau đó quay lại thư mục gốc của project:

```powershell
cd ..
```

## Chạy project

Chạy các lệnh sau tại thư mục gốc của project:

1. Build project:

   ```powershell
   sam build
   ```

2. Khởi động API local:

   ```powershell
   sam local start-api -p 3064 --docker-network employee_management_net --warm-containers LAZY
   ```

Nếu muốn bật chế độ debug, thêm `--debug` vào lệnh khởi động API:

```powershell
sam local start-api -p 3064 --docker-network employee_management_net --warm-containers LAZY --debug
```
