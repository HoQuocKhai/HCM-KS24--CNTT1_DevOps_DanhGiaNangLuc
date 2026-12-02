# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository: https://github.com/HoQuocKhai/HCM-KS24--CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `proxy` thoát mã 1; log thực tế có `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`. | Tệp chỉ chứa khối `server` lại ghi đè cấu hình Nginx cấp cao nhất. | Mount vào `/etc/nginx/conf.d/default.conf:ro`, giữ cấu hình gốc của image. | `docker compose -f junior/docker-compose.yml logs proxy`; `docker compose -f junior/docker-compose.yml exec -T proxy nginx -t`. |
| 2 | Sau khi sửa vị trí mount, cấu hình upstream vẫn trỏ đến tên không tồn tại. Xem `junior/nginx/default.conf`. | `proxy_pass` dùng `shop-app`, trong Compose tên dịch vụ là `app`. | Đổi thành `http://app:8080`; cho proxy chờ app healthy. Không đổi tên dịch vụ. | `docker compose -f junior/docker-compose.yml exec -T proxy nginx -t`; `curl -f http://localhost:8080/api/products`. |
| 3 | App lỗi tạo EntityManagerFactory, khởi động lại; nguyên nhân gốc trong log thực tế là `java.net.UnknownHostException: postgres`. | `DB_HOST=postgres` không khớp DNS dịch vụ `db`. | Dùng `DB_HOST=db`, `DB_PORT=5432`; giữ thống nhất tên DB/user/password giữa app và db. | `docker compose -f junior/docker-compose.yml logs app`; `curl -f http://localhost:8080/actuator/health` phải có `components.db.status=UP`, database `PostgreSQL`. |
| 4 | `docker compose ... ps` trước khi tạo env cảnh báo `DB_NAME/DB_USER/DB_PASSWORD/WEB_PORT variable is not set`. Đường xuất bản cổng cũng không nhất quán: app dùng `WEB_PORT=8088`, proxy cố định 8080. | Chưa có `junior/.env`; nội suy `${...}` xảy ra ở Compose, khác với biến được shell trong container đọc. | Copy env vào đúng thư mục `junior`; bắt buộc các biến DB bằng `${VAR:?...}` để thiếu cấu hình thì dừng rõ ràng. Đổi mẫu `WEB_PORT=8080` và chỉ dùng cho proxy. `.env` vẫn được Git bỏ qua. | `cp junior/.env.example junior/.env`; `docker compose -f junior/docker-compose.yml config --quiet`; `docker compose -f junior/docker-compose.yml ps`. |
| 5 | Kiểm tra cấu hình gốc thấy `depends_on: [db]` chỉ chờ container được chạy; không bảo đảm DB đã khởi tạo xong, đặc biệt trên volume mới. | Không có healthcheck và điều kiện readiness. PostgreSQL còn có server tạm phục vụ Unix socket khi init. | Healthcheck DB dùng `pg_isready -h 127.0.0.1` để chờ server TCP cuối cùng. Dùng `$${POSTGRES_USER}` và `$${POSTGRES_DB}` để shell trong container nội suy. App phụ thuộc `db: condition: service_healthy`. Không dùng sleep cố định hay restart để che lỗi. | Khởi động trên volume trống theo lệnh bên dưới; kiểm tra thời điểm DB ready, thời điểm app started và `RestartCount=0`. |
| 6 | Chưa thể thấy app/db healthy bằng `docker compose ps`; app và db chưa có healthcheck. Runtime JRE gốc chưa cài curl. | Chỉ kiểm tra container đang chạy, chưa kiểm tra HTTP và kết nối DB. | Cài curl trong runtime image trước `USER app`; healthcheck app gọi `/actuator/health` với `--fail` (HTTP 503 sẽ thất bại); đặt interval/timeout/retries/start_period cho cả app và db. | `docker compose -f junior/docker-compose.yml up -d --build --wait --wait-timeout 240`; `docker compose -f junior/docker-compose.yml ps`. |

#### Cấu hình nâng cao

- Chỉ proxy publish `${WEB_PORT:-8080}:80`; app/db không có `ports`. Dòng `8080/tcp` hoặc `5432/tcp` trong `docker ps` chỉ là EXPOSE, không phải publish ra máy.
- Cả `db`, `app`, `proxy` dùng `restart: unless-stopped`.
- App có `mem_limit: 512m`; `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75.0` để chừa bộ nhớ ngoài heap.
- `.dockerignore` bỏ `.gradle`, `build`, `bin`, `.git`, log khỏi build context để không đóng gói output/cache trên máy phát triển.

#### Lệnh kiểm chứng hệ thống

Chạy từ thư mục gốc repo (PowerShell dùng `curl.exe` thay cho alias `curl`):

```sh
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml config --quiet
docker compose -f junior/docker-compose.yml up -d --build
docker compose -f junior/docker-compose.yml up -d --wait --wait-timeout 240
docker compose -f junior/docker-compose.yml ps
curl -f http://localhost:8080/api/products
curl -f http://localhost:8080/actuator/health
docker compose -f junior/docker-compose.yml exec -T proxy nginx -t
docker inspect shoplite-km-app-1 shoplite-km-db-1 shoplite-km-proxy-1 \
  --format '{{.Name}} health={{if .State.Health}}{{.State.Health.Status}}{{end}} restarts={{.RestartCount}} memory={{.HostConfig.Memory}} ports={{json .HostConfig.PortBindings}}'
```

Kiểm thử cold start chỉ thực hiện trên volume thử nghiệm trống do phiên này vừa tạo, không dùng `down --volumes` với dữ liệu production cần giữ:

```sh
docker compose -f junior/docker-compose.yml down --volumes
docker compose -f junior/docker-compose.yml up -d --build --wait --wait-timeout 240
docker compose -f junior/docker-compose.yml logs --no-color db app
docker inspect shoplite-km-app-1 --format '{{.RestartCount}}'
```

Kết quả thực tế ngày 02/12/2026: `/api/products` trả HTTP 200 và `[]`; `/actuator/health` trả HTTP 200, tổng thể UP, db UP, database PostgreSQL; `nginx -t` thành công. DB/app healthy, cả ba dịch vụ có RestartCount=0. DB hoàn tất init và server cuối cùng ready lúc `06:56:15.835Z`; app bắt đầu lúc `06:56:18.637Z` và hoàn tất startup lúc `06:56:26.244Z`. App dùng giới hạn `536870912` byte. Chỉ proxy có host port 8080.

### Pipeline phát hành (release.yml): lỗi đã sửa

| # | Hiện tượng / xem ở đâu | Nguyên nhân | Cách sửa | Lệnh kiểm chứng |
|---|---|---|---|---|
| 1 | Push tag không kích hoạt workflow; xem bộ lọc `on.push` trong workflow gốc. | Dùng `branches: release-*` thay vì `tags`. | Bắt sự kiện push tag `release-*`. | `git push origin release-1`; xem Actions > Release image. |
| 2 | Bước test gốc chạy `./gradlew test` ở root, nơi không có wrapper; Java được thiết lập là 11. | Project Gradle nằm trong `app/` và yêu cầu Java 17. | Test trong `working-directory: app`, Temurin 17; tách job test, job image có `needs: test`. | `cd app && ./gradlew --no-daemon test`; xem job test xanh trước job image. |
| 3 | Build gốc dùng context root nhưng Dockerfile nằm trong `app/`. | Đường dẫn build context sai. | `context: ./app`. | Xem bước Build and push; `docker build -t shoplite-check app`. |
| 4 | Tên owner trong repo là `HoQuocKhai`; image registry yêu cầu tên chữ thường. Workflow gốc cũng chưa cấp quyền publish package rõ ràng. | Dùng nguyên `github.repository_owner`; thiếu `packages: write`. | Chuyển `${GITHUB_REPOSITORY_OWNER,,}` trong Bash; job image được cấp contents read/packages write; login GHCR bằng GITHUB_TOKEN. | Xem log Lowercase image owner/Login GHCR/Build and push và image `ghcr.io/hoquockhai/shoplite-km:release-1`. |
| 5 | Chưa bảo đảm tag trỏ tới commit thuộc main; chưa có latest hoặc build version. | Thiếu bước xác minh lịch sử và truyền build-arg. | Checkout đầy đủ; `git merge-base --is-ancestor "$GITHUB_SHA" origin/main`; đẩy cả tag phát hành và latest; `APP_VERSION=${{ github.ref_name }}` sử dụng ARG/ENV sẵn có trong Dockerfile. | `git merge-base --is-ancestor release-1 origin/main`; kiểm tra `/api/version`. |
| 6 | Chạy wrapper từ volume Windows trong Linux thực tế báo `line 2: \r: not found`, `syntax error`. | Working tree Windows dùng CRLF. | Đưa wrapper về LF và thêm `.gitattributes` cố định `/app/gradlew text eol=lf`; giữ quyền executable đã có trong Git. | Chạy wrapper trong container Gradle/JDK17; `git ls-files --eol app/gradlew`; actionlint. |
| 7 | Image có thể build được nhưng chưa chứng minh chạy độc lập hoặc trả version đúng. Public không được suy ra từ repo public. | Cần kiểm tra runtime và quyền truy cập package riêng. | Workflow chạy smoke test chính image vừa đẩy với profile local, kiểm tra health/db/products/version và luôn dọn container. Kiểm tra Public bằng anonymous pull sau phát hành. | Lệnh bên dưới; xem bước Smoke test released image và Package settings. |

Tên image chuẩn của bài là `ghcr.io/hoquockhai/shoplite-km`, theo tên ở yêu cầu đầu mục 4.3.2 và workflow gốc. Chỗ `shoplitekm` trong ví dụ là cách viết khác; các lệnh kiểm chứng ở đây dùng thống nhất `shoplite-km`.

```sh
# Test đúng Gradle Wrapper/JDK17 ngay cả khi máy đang có JDK21:
docker run --rm -v "$PWD/app:/workspace" -w /workspace \
  gradle:8-jdk17-alpine sh ./gradlew --no-daemon test

# Lint workflow:
docker run --rm -v "$PWD:/repo:ro" -w /repo \
  rhysd/actionlint:1.7.7 .github/workflows/release.yml

# Sau khi sửa và test, tạo tag mới trên main; không di chuyển tag đã phát hành:
git switch main
git push origin main
git tag -a release-1 -m "Release ShopLite 1"
git merge-base --is-ancestor release-1 origin/main
git push origin release-1

# Public: GitHub > Packages > shoplite-km > Package settings
# > Change visibility > Public (thao tác một lần sau lần publish đầu).
# Kiểm tra pull với cấu hình Docker trống để không dùng credential của máy:
mkdir -p /tmp/shoplite-anonymous-docker
docker --config /tmp/shoplite-anonymous-docker pull ghcr.io/hoquockhai/shoplite-km:release-1

# Chạy độc lập; 18080 để không đụng proxy production đang giữ 8080:
docker run -d --name shoplite-release-check \
  -e SPRING_PROFILES_ACTIVE=local -p 18080:8080 \
  ghcr.io/hoquockhai/shoplite-km:release-1
curl -f http://localhost:18080/actuator/health
curl -f http://localhost:18080/api/products
curl -f http://localhost:18080/api/version
docker rm -f shoplite-release-check
```

Nếu cổng 8080 trống, lệnh chạy đúng mẫu đề là `docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/hoquockhai/shoplite-km:release-1`. Endpoint version phải trả `{"version":"release-1"}`. Profile local dùng H2 nên không cần DB ngoài; hệ thống junior vẫn dùng PostgreSQL.

Kết quả kiểm thử local: 3 test ProductApiTest chạy với Gradle Wrapper 8.10.2/JDK17, BUILD SUCCESSFUL. Mốc thời gian bắt đầu bài thi không được cung cấp trong phiên AI, vì vậy không tự khẳng định đạt hạn phút 150; có thể đối chiếu thời gian push trong GitHub Actions và tag với mốc thi thực tế.

#### Bằng chứng phát hành thực tế

- Source commit: `eea74362c124b953b9b8826a67dcb88949ca8222`, đã push lên `main`. Tag annotated `release-1` trỏ đúng commit này; main và tag được push cùng một lệnh `git push --atomic origin main refs/tags/release-1`. Tag được tạo lúc **14:01:36 ngày 02/12/2026, UTC+7**. Không sửa hay di chuyển tag sau phát hành.
- [Release image run 46829298179](https://github.com/HoQuocKhai/HCM-KS24--CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46829298179): `completed / success`; job `test` xanh rồi mới chạy job `image`; Build and push và Smoke test released image đều thành công. Run tạo lúc **14:01:41**, cập nhật hoàn tất lúc **14:03:50**, cùng ngày và múi giờ UTC+7.
- [CI của source commit trên main, run 46829298273](https://github.com/HoQuocKhai/HCM-KS24--CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46829298273): `completed / success`.
- Package/image **Public đã kiểm chứng**: kéo thành công cả `ghcr.io/hoquockhai/shoplite-km:release-1` và `ghcr.io/hoquockhai/shoplite-km:latest` với Docker config tạm chỉ có `{}`, không đăng nhập registry.
- Cả hai tag có cùng digest: `sha256:b8349ca963868fc516368cfa0e9d011b8dc32297dae3b16973ad4c91eb34d8a4`. OCI label `org.opencontainers.image.revision` đúng source commit trên và `org.opencontainers.image.version=release-1`.
- Chạy chính image GHCR vừa tải bằng `SPRING_PROFILES_ACTIVE=local`, mapping `127.0.0.1:18080:8080`: health/db UP (H2), products HTTP 200, version trả đúng `{"version":"release-1"}`. Container smoke thử nghiệm đã được dọn; ba dịch vụ junior tiếp tục chạy trên cổng 8080.
- Bằng chứng này được bổ sung vào `bai_lam.md` sau khi workflow và anonymous pull hoàn tất; tag phát hành vẫn nằm trên lịch sử main.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Yêu cầu AI tự chẩn đoán hệ thống hỏng, healthcheck và phát hành theo 4.3.1–4.3.4. | Kiểm tra mã nguồn, Compose, log container, Gradle, workflow và Git trước khi sửa. | Giữ: đối chiếu cấu hình với log thực tế, không chỉ thay theo phỏng đoán. Đã tái hiện lỗi Nginx và UnknownHostException. |
| 2 | App phải chờ DB thật sự sẵn sàng ngay lần đầu. | Healthcheck DB + depends_on service_healthy; probe TCP thay vì Unix socket; `$${...}` cho biến phía container. | Giữ và cụ thể hóa `-h 127.0.0.1` để tránh server init tạm. Loại bỏ cách sleep cố định hoặc dựa vào restart vì không bảo đảm readiness. |
| 3 | Qua proxy có products 200 và health/db UP. | Sửa mount và upstream Nginx; sửa DB_HOST; cài curl, gọi Actuator để kiểm tra app. | Giữ; kiểm tra trên volume trống, đối chiếu RestartCount=0 và response thực tế. Không bỏ kiểm tra DB hoặc bật local profile trong junior để làm health xanh giả. |
| 4 | Phát hành tag release-*, chỉ push sau test, thêm latest và version. | Sửa trigger/Java/thư mục build; lowercase owner; packages write; guard main; needs test; build-arg và smoke test. | Giữ vì bám yêu cầu và tái sử dụng endpoint/version ARG đã có, không viết lại ứng dụng. Sửa cảnh báo biến vòng lặp chưa dùng do actionlint phát hiện trước push. |
| 5 | Kiểm chứng trên Windows nhưng pipeline chạy Linux. | Chạy wrapper trong Docker JDK17. | Giữ; lần đầu phát hiện CRLF, sửa EOL bằng .gitattributes rồi chạy lại 3 test thành công. Không hạ yêu cầu Java của ứng dụng để khớp JDK trên máy. |
| 6 | Xác nhận image Public. | Phân biệt quyền repo với quyền package và xác nhận anonymous pull. | Giữ; người dùng báo đã đổi Public, AI kiểm chứng sau phát hành: kéo cả release-1/latest thành công bằng Docker config trống, rồi chạy chính image đã tải để kiểm tra version/health/products. Không đưa credential vào repo/báo cáo và không coi đăng nhập Docker sẵn có là bằng chứng Public. |
