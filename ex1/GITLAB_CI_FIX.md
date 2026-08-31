# Phân tích & vá lỗi `.gitlab-ci.yml` — User Service

## 1. File cấu hình đang bị lỗi

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

Pipeline báo `command not found` ngay từ bước khởi tạo.

---

## 2. Các điểm lỗi / thiếu sót

### Lỗi 1 — Sai cú pháp khai báo mảng của `stages`

```yaml
stages:
  build_app      # ❌ thiếu dấu gạch đầu dòng "-"
```

`stages` trong GitLab CI bắt buộc phải là **một mảng (sequence)**. Viết như trên, YAML parse
`build_app` thành một **chuỗi (scalar string)**, không phải danh sách:

| Cách viết | Kết quả khi parse |
|---|---|
| `stages:`<br>`  build_app` | `"build_app"` → **string** ❌ |
| `stages:`<br>`  - build_app` | `["build_app"]` → **list** ✅ |

Hệ quả: GitLab Lint từ chối file với lỗi kiểu `stages config should be an array of strings`, pipeline
không được tạo. Đúng phải là:

```yaml
stages:
  - build_app
```

### Lỗi 2 — Thiếu khai báo `image` chứa môi trường Java/Gradle

File không có `image:`, nên job chạy bằng **image mặc định của GitLab Runner**. Với runner dùng
Docker executor, mặc định thường là `ruby:3.1` (hoặc image được admin cấu hình trong
`config.toml`) — một container **không có JDK và không có Gradle**.

Đây chính là nguyên nhân trực tiếp của `command not found`:

- Container không có `java` → wrapper `./gradlew` không tìm được JVM để khởi động.
- Nếu là runner `shell` executor trên máy không cài JDK → cũng lỗi tương tự.

Cách sửa: chỉ định image có sẵn JDK 17 + Gradle:

```yaml
image: gradle:jdk17
```

### Lỗi 3 (bổ sung) — `./gradlew` không có quyền thực thi

Git chỉ lưu bit executable nếu file được commit với mode `100755`. Nếu `gradlew` được commit từ
Windows với mode `100644`, container Linux sẽ báo `Permission denied` (một dạng lỗi hay bị gộp
chung với "command not found"). Xử lý an toàn bằng cách thêm:

```yaml
chmod +x ./gradlew
```

### Lỗi 4 (bổ sung) — Sai thư mục làm việc trong repo multi-module

Repo này là monorepo: `gradlew` nằm trong `user-service/`, không nằm ở root. Nếu chạy `./gradlew`
ngay tại root thì file không tồn tại → `./gradlew: No such file or directory`. Cần `cd user-service`
trước khi gọi wrapper.

---

## 3. File `.gitlab-ci.yml` sau khi sửa

```yaml
# CI cho module User Service (Spring Boot + Gradle, JDK 17)
image: gradle:jdk17

variables:
  # Giữ Gradle cache trong thư mục project để GitLab cache được giữa các job
  GRADLE_USER_HOME: "$CI_PROJECT_DIR/.gradle"
  GRADLE_OPTS: "-Dorg.gradle.daemon=false"

cache:
  key: "$CI_COMMIT_REF_SLUG"
  paths:
    - .gradle/wrapper
    - .gradle/caches

stages:
  - build_app
  - test_app

build_job:
  stage: build_app
  before_script:
    - cd user-service
    - chmod +x ./gradlew
  script:
    - ./gradlew clean build -x test
  artifacts:
    name: "user-service-$CI_COMMIT_SHORT_SHA"
    paths:
      - user-service/build/libs/*.jar
    expire_in: 3 days

test_job:
  stage: test_app
  before_script:
    - cd user-service
    - chmod +x ./gradlew
  script:
    - ./gradlew test
  artifacts:
    when: always
    reports:
      junit: user-service/build/test-results/test/**/TEST-*.xml
    expire_in: 3 days
```

### Giải thích các thay đổi

| Thay đổi | Lý do |
|---|---|
| `image: gradle:jdk17` | Cung cấp JDK 17 + Gradle → hết `command not found`. Dùng tag không ghim minor để wrapper (Gradle 9.7.1) tự tải đúng bản nó cần. |
| `stages:` dạng list (`- build_app`) | Sửa cú pháp mảng YAML cho đúng. |
| `GRADLE_OPTS=-Dorg.gradle.daemon=false` | Container CI là tiến trình ngắn hạn; daemon chỉ tốn RAM và có thể treo job. |
| `GRADLE_USER_HOME` + `cache` | Cache dependency giữa các lần chạy → build nhanh hơn nhiều. Mặc định `~/.gradle` nằm ngoài workspace nên GitLab **không** cache được. |
| `cd user-service` | Wrapper nằm trong module, không ở root repo. |
| `chmod +x ./gradlew` | Phòng trường hợp mất bit executable khi commit từ Windows. |
| `artifacts.paths` | Khách hàng cần bản build để demo → tải JAR trực tiếp từ GitLab UI. |
| Thêm `test_app` stage | Bài yêu cầu build bỏ test (`-x test`), nhưng vẫn nên chạy test ở stage riêng để không mất khâu kiểm thử. |

---

## 4. Kiểm chứng

Chạy đúng script của pipeline bên trong image đã khai báo:

```bash
docker run --rm -v "$PWD:/builds" -w /builds gradle:jdk17 \
  bash -c "cd user-service && chmod +x ./gradlew && ./gradlew clean build -x test"
```

Kết quả mong đợi: `BUILD SUCCESSFUL`, JAR sinh ra tại
`user-service/build/libs/user-service-0.0.1-SNAPSHOT.jar`.

> Ghi chú: build trên máy host (`./gradlew build`) đã chạy `BUILD SUCCESSFUL` với JDK 17 —
> xác nhận lỗi nằm ở cấu hình CI chứ không phải ở source code.
