# 🐳 Docker CLI — Tài liệu tra cứu nhanh

> Cập nhật: 2025 · Docker Engine 25+ · Dùng kèm Docker Compose

---

## Mục lục
- [Khái niệm cốt lõi](#khái-niệm-cốt-lõi)
- [Image](#image)
- [Container](#container)
- [Volume](#volume)
- [Network](#network)
- [Docker Compose](#docker-compose)
- [Dockerfile](#dockerfile)
- [Dọn dẹp](#dọn-dẹp)
- [Mẹo & Thực hành tốt](#mẹo--thực-hành-tốt)
- [Cheat sheet nhanh](#cheat-sheet-nhanh)

---

## Khái niệm cốt lõi

```
Image       ← Bản thiết kế (read-only). Ví dụ: ubuntu:22.04, python:3.12
Container   ← Instance đang chạy từ image (có thể ghi)
Volume      ← Lưu trữ dữ liệu bền vững, độc lập với container
Network     ← Mạng ảo để các container giao tiếp với nhau
Registry    ← Kho chứa image (Docker Hub, GHCR, AWS ECR...)
```

```
Dockerfile  →  docker build  →  Image  →  docker run  →  Container
                                  ↑
                             docker pull (từ Registry)
```

---

## Image

```bash
# Tìm kiếm image trên Docker Hub
docker search nginx
docker search python --filter is-official=true

# Tải image về máy
docker pull nginx
docker pull python:3.12-slim          # Chỉ định tag
docker pull ubuntu:22.04

# Liệt kê image đang có
docker images
docker image ls

# Xem thông tin chi tiết
docker inspect nginx

# Xem các lớp (layer) của image
docker history python:3.12-slim

# Xóa image
docker rmi nginx
docker image rm python:3.11

# Đặt tag cho image
docker tag my-app:latest my-app:v1.0.0

# Đẩy image lên registry
docker push username/my-app:v1.0.0

# Lưu image ra file (backup)
docker save -o my-app.tar my-app:latest

# Tải image từ file
docker load -i my-app.tar
```

---

## Container

### Chạy container

```bash
# Chạy cơ bản
docker run nginx

# Chạy nền (detached)
docker run -d nginx

# Chạy và đặt tên
docker run -d --name web-server nginx

# Map port: host:container
docker run -d -p 8080:80 nginx
docker run -d -p 127.0.0.1:8080:80 nginx   # Chỉ cho phép localhost

# Mount volume: host_path:container_path
docker run -d -v /data:/app/data nginx
docker run -d -v $(pwd):/app nginx           # Mount thư mục hiện tại

# Truyền biến môi trường
docker run -d -e DB_HOST=localhost -e DB_PORT=5432 my-app
docker run -d --env-file .env my-app         # Từ file .env

# Giới hạn tài nguyên
docker run -d --memory="512m" --cpus="1.0" my-app

# Tự xóa sau khi dừng
docker run --rm ubuntu echo "hello"

# Chạy interactive (vào terminal)
docker run -it ubuntu bash
docker run -it python:3.12 python
```

### Quản lý container

```bash
# Liệt kê container đang chạy
docker ps
docker container ls

# Liệt kê tất cả (kể cả đã dừng)
docker ps -a

# Dừng container (gửi SIGTERM, chờ 10s rồi SIGKILL)
docker stop web-server

# Dừng ngay lập tức (SIGKILL)
docker kill web-server

# Khởi động lại
docker restart web-server

# Xóa container (phải dừng trước)
docker rm web-server

# Dừng và xóa cùng lúc
docker rm -f web-server

# Xem log
docker logs web-server
docker logs -f web-server          # Theo dõi log realtime
docker logs --tail 100 web-server  # 100 dòng cuối
docker logs --since 1h web-server  # Log 1 giờ gần nhất

# Vào terminal của container đang chạy
docker exec -it web-server bash
docker exec -it web-server sh      # Nếu không có bash

# Chạy lệnh trong container
docker exec web-server cat /etc/nginx/nginx.conf

# Xem tài nguyên container đang dùng
docker stats
docker stats web-server            # Chỉ một container

# Xem thông tin chi tiết
docker inspect web-server

# Copy file giữa host và container
docker cp file.txt web-server:/app/file.txt   # host → container
docker cp web-server:/app/log.txt ./log.txt   # container → host
```

---

## Volume

```bash
# Tạo volume
docker volume create my-data

# Liệt kê volume
docker volume ls

# Xem thông tin volume
docker volume inspect my-data

# Dùng volume khi chạy container
docker run -d -v my-data:/app/data postgres:16

# Xóa volume
docker volume rm my-data

# Xóa volume không được dùng bởi container nào
docker volume prune

# Backup dữ liệu từ volume ra file tar
docker run --rm \
  -v my-data:/data \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/backup.tar.gz /data
```

### Named Volume vs Bind Mount

```bash
# Named volume — Docker quản lý, dữ liệu bền vững
docker run -v my-data:/app/data postgres

# Bind mount — Map thẳng thư mục host, dùng khi dev
docker run -v $(pwd)/src:/app/src node:20

# tmpfs mount — Lưu trong RAM, mất khi container dừng
docker run --tmpfs /tmp my-app
```

---

## Network

```bash
# Liệt kê network
docker network ls

# Tạo network
docker network create my-network
docker network create --driver bridge my-network

# Kết nối container vào network khi chạy
docker run -d --network my-network --name db postgres:16
docker run -d --network my-network --name api my-app

# Sau khi đã chạy
docker network connect my-network web-server

# Ngắt kết nối
docker network disconnect my-network web-server

# Xem thông tin network
docker network inspect my-network

# Xóa network
docker network rm my-network
docker network prune    # Xóa network không được dùng
```

> 💡 Các container cùng network có thể giao tiếp qua **tên container** thay vì IP
> ```bash
> # Trong container "api", kết nối tới "db" bằng tên
> psql -h db -U postgres
> ```

---

## Docker Compose

### File `docker-compose.yml` mẫu

```yaml
version: "3.9"

services:
  api:
    build: .                          # Build từ Dockerfile trong thư mục hiện tại
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/mydb
    env_file:
      - .env
    volumes:
      - .:/app                        # Bind mount cho development
    depends_on:
      db:
        condition: service_healthy    # Chờ db healthy mới start
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### Lệnh Docker Compose

```bash
# Khởi động tất cả services (nền)
docker compose up -d

# Build lại image trước khi chạy
docker compose up -d --build

# Dừng và xóa container (giữ volume)
docker compose down

# Dừng, xóa container VÀ volume
docker compose down -v

# Xem log
docker compose logs
docker compose logs -f api         # Theo dõi log service "api"

# Xem trạng thái các service
docker compose ps

# Vào terminal service
docker compose exec api bash

# Chạy lệnh một lần (container tạm, tự xóa)
docker compose run --rm api python manage.py migrate

# Restart một service
docker compose restart api

# Scale service (chạy nhiều instance)
docker compose up -d --scale api=3

# Pull image mới nhất cho tất cả service
docker compose pull

# Xem cấu hình sau khi merge
docker compose config
```

---

## Dockerfile

```dockerfile
# ── Chọn base image ──────────────────────────────────────
FROM python:3.12-slim

# ── Metadata ─────────────────────────────────────────────
LABEL maintainer="team@example.com"

# ── Biến môi trường ───────────────────────────────────────
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_HOME=/app

# ── Thư mục làm việc ─────────────────────────────────────
WORKDIR $APP_HOME

# ── Cài dependencies trước (tận dụng layer cache) ────────
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ── Copy source code ──────────────────────────────────────
COPY . .

# ── Tạo user không phải root (bảo mật) ───────────────────
RUN adduser --disabled-password --gecos "" appuser
USER appuser

# ── Expose port ───────────────────────────────────────────
EXPOSE 8000

# ── Lệnh chạy mặc định ───────────────────────────────────
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Multi-stage build — giảm kích thước image

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (chỉ giữ output)
FROM nginx:alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Lệnh build

```bash
# Build image
docker build -t my-app .
docker build -t my-app:v1.0.0 .
docker build -f Dockerfile.prod -t my-app:prod .

# Build không dùng cache
docker build --no-cache -t my-app .

# Xem kết quả từng bước
docker build --progress=plain -t my-app .
```

---

## Dọn dẹp

```bash
# Xóa tất cả container đã dừng
docker container prune

# Xóa image không được dùng (dangling)
docker image prune

# Xóa tất cả image không có container đang dùng
docker image prune -a

# Xóa volume không được dùng
docker volume prune

# Xóa network không được dùng
docker network prune

# ✅ Dọn sạch tất cả cùng lúc (container, image, network, cache)
docker system prune

# Dọn sạch kể cả volume (CẨN THẬN — mất dữ liệu!)
docker system prune -a --volumes

# Xem dung lượng Docker đang dùng
docker system df
docker system df -v    # Chi tiết từng thành phần
```

---

## Mẹo & Thực hành tốt

### 1. Dùng image slim/alpine để giảm kích thước

```dockerfile
# ❌ Image đầy đủ — nặng ~1GB
FROM python:3.12

# ✅ Slim — nhẹ hơn nhiều (~130MB)
FROM python:3.12-slim

# ✅ Alpine — nhỏ nhất (~50MB, nhưng có thể gặp vấn đề tương thích)
FROM python:3.12-alpine
```

### 2. Tận dụng layer cache khi viết Dockerfile

```dockerfile
# ❌ Copy tất cả trước — dependencies rebuild mỗi khi đổi code
COPY . .
RUN pip install -r requirements.txt

# ✅ Copy requirements trước — cache layer nếu chưa thay đổi
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

### 3. Dùng `.dockerignore`

```dockerignore
# .dockerignore
__pycache__/
*.pyc
.env
.git/
.gitignore
node_modules/
dist/
*.log
README.md
```

### 4. Không chạy container với quyền root

```dockerfile
# Tạo user thường và chuyển sang
RUN adduser --disabled-password appuser
USER appuser
```

### 5. Health check cho container

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

```bash
# Xem trạng thái health
docker ps   # Cột STATUS hiển thị "healthy" / "unhealthy"
docker inspect --format='{{.State.Health.Status}}' web-server
```

### 6. Quản lý secrets đúng cách

```bash
# ❌ Hardcode trong Dockerfile
ENV DB_PASSWORD=secret123

# ✅ Truyền qua biến môi trường lúc chạy
docker run -e DB_PASSWORD=$DB_PASSWORD my-app

# ✅ Dùng Docker secrets (Swarm/production)
echo "secret123" | docker secret create db_password -
docker service create --secret db_password my-app
```

---

## Cheat sheet nhanh

```
# Image
docker pull <image>               # Tải image
docker images                     # Liệt kê image
docker rmi <image>                # Xóa image
docker build -t <name> .          # Build từ Dockerfile

# Container
docker run -d -p 8080:80 <image>  # Chạy nền, map port
docker run -it <image> bash       # Chạy interactive
docker ps                         # Container đang chạy
docker ps -a                      # Tất cả container
docker stop <container>           # Dừng container
docker rm <container>             # Xóa container
docker logs -f <container>        # Xem log realtime
docker exec -it <container> bash  # Vào terminal
docker stats                      # Xem tài nguyên
docker inspect <container>        # Thông tin chi tiết
docker cp <src> <dst>             # Copy file

# Volume
docker volume create <name>       # Tạo volume
docker volume ls                  # Liệt kê
docker volume rm <name>           # Xóa

# Network
docker network create <name>      # Tạo network
docker network ls                 # Liệt kê
docker network connect <net> <c>  # Kết nối container

# Compose
docker compose up -d              # Khởi động
docker compose up -d --build      # Build lại rồi khởi động
docker compose down               # Dừng và xóa
docker compose down -v            # Xóa cả volume
docker compose logs -f            # Xem log
docker compose exec <svc> bash    # Vào terminal service
docker compose ps                 # Trạng thái service

# Dọn dẹp
docker system prune               # Dọn tất cả (trừ volume)
docker system df                  # Xem dung lượng
```

---

*Tham khảo đầy đủ: [docs.docker.com](https://docs.docker.com)*
*Docker Hub: [hub.docker.com](https://hub.docker.com)*