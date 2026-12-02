# Hướng dẫn làm bài Đánh giá năng lực DevOps – Đề 01 (ShopLite)

Tài liệu này tổng hợp lộ trình từng bước dựa trên `De_thi_01_K24_DevOps_DanhGia.pdf` và mã nguồn trong `shoplite.bundle`.

> [!CAUTION]
> **Quy định thi bắt buộc:**
> - **Pha 1 (phút 0 → 90 — Mục 3.2, 4.1, 4.2):** Mức **AI-0** (không dùng chatbot, Copilot, hay tiện ích AI). Phải push lên `main` và tag `v1.0.0` **trước phút 90** (mốc 1).
> - **Pha 2 (phút 90 → 150 — Mục 4.3):** Mức **AI-2** (được dùng AI do phòng thi mở, bắt buộc ghi nhật ký vào `bai_lam.md`). Push lên `main` và tag `release-*` **trước phút 150** (mốc 2).
> - **Không sửa:** `app/src/`, `.devcontainer/`, `intern/site/`.
> - **Không commit:** tệp `.env` chứa mật khẩu thật (chỉ commit `.env.example`).

---

## Bước 0. Khởi tạo repository & GitHub Codespaces (Mục 3.2)

1. Tạo một repository **public, hoàn toàn rỗng** (không khởi tạo `README.md`, `.gitignore` hay license) trên GitHub với tên đúng cú pháp: `[Tên Lớp]_DevOps_DanhGiaNangLuc`.
2. Tại thư mục chứa `shoplite.bundle` trên máy cá nhân, mở terminal và chạy (thay `<tk>/<repo>` bằng tài khoản và tên repo của bạn):

```bash
git clone shoplite.bundle shoplite
cd shoplite
git branch --track feature/bao-cao origin/feature/bao-cao
git remote set-url origin https://github.com/<tk>/<repo>.git
git push -u origin main feature/bao-cao
```

3. Trên GitHub repository → **Code > Codespaces > Create codespace on main**.
4. Khi máy ảo Codespace khởi động xong, mở Terminal trong Codespace và chạy:

```bash
docker version
java -version
git branch --track feature/bao-cao origin/feature/bao-cao
```

---

## Pha 1 — Mục 4.1: Tầng Intern

### 4.1.1. Dọn lịch sử Git (trên nhánh `main`)

1. **Merge nhánh `feature/bao-cao` vào `main` (tạo merge commit, không rebase):**

```bash
git checkout main
git merge feature/bao-cao
```

2. **Giải quyết xung đột ở `CHANGELOG.md`:**
   Mở `CHANGELOG.md`, giữ **cả hai dòng mới** của hai nhánh và xóa hết các dấu xung đột (`<<<<<<<`, `=======`, `>>>>>>>`):

```markdown
# Nhật ký thay đổi ShopLite

## 1.0.0
- Quản lý sản phẩm: thêm, xem danh sách
- Kiểm tra sức khoẻ ứng dụng: GET /actuator/health
- Báo cáo doanh thu theo tháng
```

   Lưu tệp rồi commit merge:

```bash
git add CHANGELOG.md
git commit
```

3. **Hoàn tác commit `"Tạm tắt test cho build nhanh"` bằng `git revert`:**
   Kiểm tra lịch sử để lấy đúng mã commit (trong bundle là `8e01f97`, commit này thêm `enabled = false` vào `app/build.gradle`):

```bash
git log --oneline
git revert 8e01f97
```

   Kiểm tra test đã chạy lại bình thường:

```bash
cd app && ./gradlew test && cd ..
```

4. **Ngừng theo dõi `.env` và thêm vào `.gitignore` (không viết lại lịch sử):**

```bash
git rm --cached .env
```

   Mở `.gitignore` và thêm vào cuối tệp (chặn mọi `.env` nhưng vẫn cho phép `.env.example` ở bước sau):

```gitignore
.env
**/.env
```

   Commit thay đổi:

```bash
git add .gitignore
git commit -m "Ngừng theo dõi .env và thêm vào .gitignore"
```

5. **Gắn annotated tag `v1.0.0` và push lên GitHub:**

```bash
git tag -a v1.0.0 -m "Hoàn thành dọn lịch sử Git"
git push origin main v1.0.0
```

### 4.1.2. Trang tĩnh bằng Nginx (`intern/run_nginx.sh`)

Ghi vào tệp `intern/run_nginx.sh` (xóa container cũ trước nếu tồn tại để chạy lại lần hai không bị lỗi):

```sh
#!/bin/sh
docker rm -f web-tinh 2>/dev/null || true
docker run -d \
  --name web-tinh \
  --restart unless-stopped \
  -p 8081:80 \
  -v "$(pwd)/intern/site:/usr/share/nginx/html:ro" \
  nginx:1.27-alpine
```

Kiểm tra chạy nhiều lần liên tiếp:

```bash
sh intern/run_nginx.sh
sh intern/run_nginx.sh
curl -i http://localhost:8081
```

### 4.1.3. PostgreSQL bằng image có sẵn (`intern/run_db.sh`)

Ghi vào tệp `intern/run_db.sh`:

```sh
#!/bin/sh
docker rm -f db-thu 2>/dev/null || true
docker run -d \
  --name db-thu \
  --restart unless-stopped \
  -e POSTGRES_DB=shoplite \
  -e POSTGRES_USER=shoplite \
  -e POSTGRES_PASSWORD=thu123 \
  -p 5433:5432 \
  -v pgdata-thu:/var/lib/postgresql/data \
  postgres:16-alpine
```

Kiểm tra và commit:

```bash
sh intern/run_db.sh
sh intern/run_db.sh
docker ps -a
git add intern/run_nginx.sh intern/run_db.sh
git commit -m "Hoàn thành script chạy Nginx và PostgreSQL tầng Intern"
git push origin main
```

---

## Pha 1 — Mục 4.2: Tầng Fresher

### 4.2.1. Multi-stage Dockerfile (`app/Dockerfile`)

Tạo tệp `app/Dockerfile`:
- Stage `build` dùng `eclipse-temurin:17-jdk-alpine` để build ra `shoplite.jar`.
- Stage cuối dùng `eclipse-temurin:17-jre-alpine` (nhỏ gọn dưới 350 MB, không chứa JDK/Gradle/mã nguồn, có sẵn `wget` cho healthcheck).
- Tạo user thường `appuser` (không chạy dưới quyền `root`).
- Khai báo `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` để hỗ trợ truyền phiên bản lúc build.

```dockerfile
# Giai đoạn build
FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /app
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon || true
COPY src ./src
RUN ./gradlew bootJar --no-daemon -x test

# Giai đoạn chạy
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=build /app/build/libs/shoplite.jar app.jar
RUN chown appuser:appgroup app.jar

USER appuser

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Kiểm tra:

```bash
docker build -t shoplite app
docker images shoplite
docker run --rm -d --name test-app -p 8080:8080 -e SPRING_PROFILES_ACTIVE=local shoplite
curl -i http://localhost:8080/actuator/health
docker rm -f test-app
```

### 4.2.2. Docker Compose (`docker-compose.yml` và `.env.example`)

1. Tạo `.env.example` ở thư mục gốc với đúng 4 khoá:

```dotenv
DB_NAME=shoplite
DB_USER=shoplite
DB_PASSWORD=shoplite
APP_PORT=8080
```

2. Tạo `docker-compose.yml` ở thư mục gốc:

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - shoplite-db-data:/var/lib/postgresql/data
    networks:
      - shoplite-net

  app:
    build: ./app
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    ports:
      - "${APP_PORT}:8080"
    depends_on:
      - db
    networks:
      - shoplite-net

volumes:
  shoplite-db-data:

networks:
  shoplite-net:
```

3. Kiểm tra hoạt động và lưu bền dữ liệu qua volume:

```bash
cp .env.example .env
docker compose up -d --build
curl -i http://localhost:8080/actuator/health
curl -X POST http://localhost:8080/api/products -H "Content-Type: application/json" -d '{"name":"Bút bi","price":5000}'
docker compose down
docker compose up -d
curl http://localhost:8080/api/products
docker compose down
```

### 4.2.3. CI bằng GitHub Actions (`.github/workflows/ci.yml`)

Tạo tệp `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle

      - name: Run tests
        run: ./gradlew test

      - name: Build jar
        run: ./gradlew bootJar

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: shoplite-jar
          path: app/build/libs/shoplite.jar
```

Commit, push lên `main` **trước phút 90** và kiểm tra tab **Actions** trên GitHub phải **xanh**:

```bash
git status
git add app/Dockerfile .env.example docker-compose.yml .github/workflows/ci.yml
git commit -m "Hoàn thành Dockerfile, Docker Compose và CI"
git push origin main
```

---

## Pha 2 — Mục 4.3: Tầng Junior

### 4.3.1. Sửa hệ thống production (`junior/`)

Các lỗi trong cấu hình ban đầu:
1. **Lệch tên biến môi trường ở `db`:** `junior/docker-compose.yml` dùng `${DB_PASS}` trong khi `junior/.env.example` đặt `DB_PASSWORD` → sửa thành `${DB_PASSWORD}`.
2. **Sai `DB_HOST` ở `app`:** đang đặt `localhost` (trỏ vào chính container `app`) → sửa thành `db`.
3. **Trùng cổng `8080` trên host:** cả `app` (`8080:8080`) và `proxy` (`8080:80`) cùng mở cổng `8080`. Bỏ `ports` của `app` (và `db` không mở cổng), chỉ để `proxy` mở `8080:80` (đạt luôn tiêu chí nâng cao `DO-JA1`).
4. **Nginx trỏ sai cổng:** `junior/nginx/default.conf` dùng `proxy_pass http://app:8081;` → sửa thành `http://app:8080;`.
5. **Thiếu healthcheck & chờ DB sẵn sàng:** thêm `healthcheck` cho `db` và `app`, dùng `depends_on` với `condition: service_healthy` để `app` chỉ chạy khi `db` đã sẵn sàng thật.
6. **Nâng cao (`DO-JA1`, `DO-JA2`):** đặt `restart: unless-stopped` cho cả 3 dịch vụ và giới hạn bộ nhớ `mem_limit: 512m` cho `app`.

**Nội dung `junior/nginx/default.conf` sau khi sửa:**

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Nội dung `junior/docker-compose.yml` sau khi sửa:**

```yaml
name: shoplite-prod

services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: shoplite
      POSTGRES_USER: shoplite
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - prod-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shoplite -d shoplite"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build: ../app
    restart: unless-stopped
    mem_limit: 512m
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: shoplite
      DB_USER: shoplite
      DB_PASSWORD: ${DB_PASSWORD}
      APP_VERSION: prod
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/actuator/health | grep -q '\"UP\"'"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s

  proxy:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      app:
        condition: service_healthy

volumes:
  prod-db:
```

Kiểm tra trên volume trống:

```bash
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml down -v
docker compose -f junior/docker-compose.yml up -d --build
docker compose -f junior/docker-compose.yml ps
curl -i http://localhost:8080/api/products
curl -i http://localhost:8080/actuator/health
```

### 4.3.2. Sửa pipeline phát hành (`.github/workflows/release.yml`)

Các lỗi trong `.github/workflows/release.yml` ban đầu:
1. `java-version: '11'` → sửa thành `'17'` theo `app/build.gradle`.
2. `./gradlew test` chạy sai thư mục → thêm `working-directory: app`.
3. `secrets.GHCR_TOKEN` không tồn tại → đổi sang `${{ secrets.GITHUB_TOKEN }}` và thêm `permissions: packages: write`.
4. `context: .` sai vị trí Dockerfile → đổi thành `context: ./app`.
5. `github.repository_owner` có thể có chữ hoa → chuyển về chữ thường trước khi gắn tag GHCR.
6. **Nâng cao (`DO-JA3`, `DO-JA4`):** tách job `test` trước `image` (`needs: test`), gắn thêm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}`.

```yaml
name: Release image

on:
  push:
    tags:
      - 'release-*'

permissions:
  contents: read
  packages: write

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle
      - name: Test
        run: ./gradlew test

  image:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Lowercase owner
        id: owner
        run: echo "value=$(echo '${{ github.repository_owner }}' | tr '[:upper:]' '[:lower:]')" >> "$GITHUB_OUTPUT"

      - name: Login GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: ./app
          push: true
          build-args: |
            APP_VERSION=${{ github.ref_name }}
          tags: |
            ghcr.io/${{ steps.owner.outputs.value }}/shoplite:${{ github.ref_name }}
            ghcr.io/${{ steps.owner.outputs.value }}/shoplite:latest
```

### 4.3.3. Cập nhật `bai_lam.md`, đẩy tag `release-1` & công khai package

1. Điền đầy đủ thông tin cá nhân, checklist Pha 1, bảng báo cáo sự cố `junior/`, lỗi `release.yml` và **Nhật ký dùng AI** trong `bai_lam.md`.
2. Commit, push lên `main`, gắn tag `release-1` trên `main` và push tag:

```bash
git add junior/docker-compose.yml junior/nginx/default.conf .github/workflows/release.yml bai_lam.md
git commit -m "Sửa hệ thống junior, pipeline release và cập nhật bai_lam.md"
git push origin main
git tag release-1
git push origin release-1
```

3. Kiểm tra tab **Actions** trên GitHub cho workflow `Release image` chạy xanh.
4. Vào GitHub → **Packages > shoplite > Package settings > Change visibility > Public**.
5. Chạy thử image từ GHCR (thay `<tk_thuong>` bằng tài khoản GitHub viết thường):

```bash
docker run --rm -d --name verify-release -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/<tk_thuong>/shoplite:release-1
curl http://localhost:8080/api/version
curl http://localhost:8080/actuator/health
docker rm -f verify-release
```

6. Kiểm tra lại commit, tag (`v1.0.0`, `release-1`) và tab Actions trên GitHub trước phút 150, sau đó **xóa Codespace**.
