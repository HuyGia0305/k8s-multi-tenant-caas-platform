# Kubernetes Multi-Tenant CaaS Platform

[![Policy-as-Code CI](https://github.com/HuyGia0305/k8s-multi-tenant-caas-platform/actions/workflows/policy-check.yml/badge.svg)](https://github.com/HuyGia0305/k8s-multi-tenant-caas-platform/actions/workflows/policy-check.yml)

Nền tảng **Container-as-a-Service (CaaS)** đa người thuê (**Multi-tenancy**) xây dựng trên **Kubernetes**, tích hợp phòng vệ chiều sâu (**Defense-in-Depth**) từ cô lập tài nguyên, phân quyền tối thiểu **RBAC**, mạng **Zero-Trust NetworkPolicy**, thực thi **Policy-as-Code** bằng **Kyverno**, đến giám sát tập trung **Prometheus/Grafana** và bộ kiểm thử chấp nhận tự động.

---

## 1. Tổng quan dự án & Điểm nhấn kỹ thuật

Dự án giải quyết bài toán vận hành một cụm Kubernetes dùng chung cho nhiều nhóm phát triển (**Tenant A, B, C**) sao cho mỗi nhóm có thể tự triển khai workload một cách an toàn mà không làm ảnh hưởng đến tài nguyên, dữ liệu hay bảo mật của các nhóm khác.

### Điểm nhấn kỹ thuật
- **Multi-Tenancy & Resource Isolation:** Phân tách 3 tenant độc lập (`team-dev-a`, `team-dev-b`, `team-dev-c`) và 1 namespace dịch vụ dùng chung (`team-shared`). Mỗi tenant được giới hạn trần bằng **ResourceQuota** (`1 CPU / 1Gi RAM` requests, `2 CPU / 2Gi RAM` limits, tối đa `6 Pods`, giới hạn số lượng Deployment/Service/ConfigMap/PVC) kết hợp **LimitRange** kiểm soát min/max và tự động điền tài nguyên mặc định cho container (`100m/128Mi` requests, `250m/256Mi` limits).
- **Least-Privilege RBAC & Data Isolation:** Tách biệt quyền thao tác cho từng tenant thông qua `ServiceAccount` và `Role`/`RoleBinding` (không có quyền đọc `Secret` chéo namespace, tắt `automountServiceAccountToken` trên default ServiceAccount). Tầng dữ liệu cô lập đến từng tenant bằng **PostgreSQL role/database riêng** (`caas_team_a`, `caas_team_b`) và **Redis ACL** giới hạn theo key prefix.
- **Zero-Trust NetworkPolicy:** Áp dụng mô hình **Default-Deny** (chặn toàn bộ Ingress & Egress) trên tất cả namespace tenant và `team-shared`, sau đó chỉ mở ngoại lệ tối thiểu (allowlist) cho: CoreDNS (`UDP/TCP 53`), traffic nội bộ cùng namespace, kết nối đến PostgreSQL (`TCP 5432`) & Redis (`TCP 6379`) trong `team-shared`, và Prometheus scrape metrics (`TCP 8080`).
- **Policy-as-Code với Kyverno & Pod Security Standards:** Kết hợp nhãn **Pod Security Admission (`restricted`)** ở mức namespace với **Kyverno ClusterPolicy** (sử dụng CEL expressions ở chế độ `Enforce`) để:
  - Chỉ cho phép container image từ các registry đã duyệt và bắt buộc gắn tag phiên bản hoặc digest (chặn `:latest` và untrusted registry).
  - Bắt buộc container hardening: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, và khai báo đầy đủ CPU/Memory requests & limits.
- **Automated Validation & CI Policy Gate:** Tích hợp **GitHub Actions** (`.github/workflows/policy-check.yml`) chạy `kubeconform` xác thực schema manifest và `kyverno` CLI kiểm thử tự động cả positive cases (workload hợp lệ) lẫn negative cases (manifest vi phạm chính sách), kết hợp bộ **31 Acceptance Tests** (`scripts/validate-platform.ps1`) kiểm chứng trực tiếp trên cụm.
- **Observability với Prometheus & Grafana:** Triển khai `kube-prometheus-stack` qua Helm (tách biệt trong namespace `monitoring` để không chiếm dụng quota của tenant), thu thập metrics hệ thống (`cAdvisor`, `kube-state-metrics`, `Node Exporter`) và metrics ứng dụng qua `ServiceMonitor`, trực quan hóa trên Grafana dashboard theo từng tenant.

---

## 2. Kiến trúc hệ thống

Hệ thống vận hành trên cụm Kubernetes đa node (`k3d`: 1 server + 2 agents) với phân tầng rõ ràng giữa Control Plane, Platform Services, Shared Services và các Tenant Namespaces:

```text
+---------------------------------------------------------------------------------------+
|                      KUBERNETES CONTROL PLANE (k3d: 1 Server + 2 Agents)              |
|  API Server | Scheduler | Controller Manager | Pod Security Admission (restricted)    |
+------------------------------------+--------------------------------------------------+
                                     |
        +----------------------------+----------------------------+
        |                                                         |
        v                                                         v
+---------------------------------------+         +-------------------------------------+
|     PLATFORM SERVICES NAMESPACES      |         |    SHARED SERVICES (team-shared)    |
|---------------------------------------|         |-------------------------------------|
| [kyverno]                             |         | - ResourceQuota riêng               |
|  • Admission Controller (CEL Enforce) |         | - Default-Deny NetworkPolicy        |
|  • Image Allowlist & Hardening Rules  |         |   (Allow Ingress 5432/6379 từ A/B/C)|
|                                       |         |                                     |
| [monitoring]                          |         | [shared-postgres] (PVC local-path)  |
|  • Prometheus + ServiceMonitor        |         |   ├─ DB/Role: caas_team_a (team_a)  |
|  • Grafana (Tenant Resource Dashboard)|         |   └─ DB/Role: caas_team_b (team_b)  |
|  • kube-state-metrics & Node Exporter |         |                                     |
+-------------------+-------------------+         | [shared-redis] (ACL per-tenant)     |
                    | Scrape :8080/metrics        |   ├─ User: team_a (prefix isolation)|
                    |                             |   └─ User: team_b (prefix isolation)|
                    v                             +------------------+------------------+
=====================================================================^===================
                     ZERO-TRUST BOUNDARY (Default-Deny Cross-Tenant) | TCP 5432 / 6379
=====================================================================+===================
        |                              |                              |
        v                              v                              v
+-----------------------+    +-----------------------+    +-----------------------+
|  TENANT A             |    |  TENANT B             |    |  TENANT C             |
|  ns: team-dev-a       |    |  ns: team-dev-b       |    |  ns: team-dev-c       |
|-----------------------|    |-----------------------|    |-----------------------|
| • PSA: restricted     |    | • PSA: restricted     |    | • PSA: restricted     |
| • Quota: 1c/1Gi req   |    | • Quota: 1c/1Gi req   |    | • Quota: 1c/1Gi req   |
|          2c/2Gi lim   |    |          2c/2Gi lim   |    |          2c/2Gi lim   |
| • LimitRange:         |    | • LimitRange:         |    | • LimitRange:         |
|   50m-500m / 64-512Mi |    |   50m-500m / 64-512Mi |    |   50m-500m / 64-512Mi |
| • RBAC: dev-user-a    |    | • RBAC: dev-user-b    |    | • RBAC: dev-user-c    |
|   (CRUD Deploy/Svc,   |    |   (CRUD Deploy,       |    |   (Create/Update      |
|    no raw Pod)        |    |    no delete Svc/CM)  |    |    Deploy, no delete) |
| • NetPol: Deny Cross  | X  | • NetPol: Deny Cross  | X  | • NetPol: Deny Cross  |
|-----------------------|<-->|-----------------------|<-->|-----------------------|
| Workloads:            |    | Workloads:            |    | Workloads:            |
|  - team-a-api (:8080) |    |  - team-b-api (:8080) |    |  - team-c-web (:8080) |
|  - nginx-a (:8080)    |    |  - httpbin-b (:8080)  |    |                       |
+-----------------------+    +-----------------------+    +-----------------------+
         (X = Cross-tenant TCP traffic bị chặn bởi Zero-Trust NetworkPolicy)
```

### Ma trận phân quyền RBAC theo Tenant

| Tenant | ServiceAccount | Deployments | Pods | Services / ConfigMaps | Secrets |
|---|---|---|---|---|---|
| **Team A** | `dev-user-a` | CRUD | `get`, `list`, `watch` *(cấm tạo raw Pod)* | CRUD | Không cấp quyền |
| **Team B** | `dev-user-b` | CRUD | `get`, `list`, `watch` | `get`, `list`, `watch`, `create`, `update`, `patch` *(cấm xóa)* | Không cấp quyền |
| **Team C** | `dev-user-c` | `get`, `list`, `watch`, `create`, `update`, `patch` *(cấm xóa)* | Không cấp quyền | `get`, `list`, `watch` | Không cấp quyền |

---

## 3. Cấu trúc thư mục

```text
k8s-multi-tenant-caas-platform/
├── .github/
│   └── workflows/
│       └── policy-check.yml         # CI tự động kiểm tra kubeconform & Kyverno Policy-as-Code
├── apps/                            # Mã nguồn & Dockerfile của các API mẫu (Python + /metrics)
│   ├── team-a/
│   └── team-b/
├── namespaces/
│   └── tenants.yaml                 # Khai báo 3 tenant namespaces (PSA restricted) & team-shared
├── manifests/
│   └── apps/                        # Deployment, Service, Postgres init & ServiceMonitor cho các workload
│       └── movie-streaming-workload.yaml # Workload ứng dụng web PHP chuẩn bảo mật (non-root, probes, quota-compliant)
├── kyverno/
│   ├── policies.yaml                # ClusterPolicy (CEL) kiểm soát image registry, tag, hardening & resources
│   └── values.yaml                  # Cấu hình Helm cho Kyverno controllers
├── security/
│   └── default-serviceaccounts.yaml # Tắt automountServiceAccountToken cho default SA ở các tenant
├── monitoring/
│   ├── values.yaml                  # Cấu hình Helm cho kube-prometheus-stack (storage, retention, limits)
│   └── tenant-dashboard.yaml        # ConfigMap Grafana dashboard giám sát tài nguyên theo tenant
├── examples/                        # Manifest kiểm thử negative/positive (root, :latest, untrusted registry, quota, CPU load)
├── scripts/
│   ├── validate-platform.ps1        # Bộ Acceptance Test tự động (31 ca kiểm thử, hỗ trợ -IncludeCpuLoad)
│   ├── demo_ui.py                   # Giao diện Web kiểm thử & demo tương tác (Python stdlib, port 8765)
│   ├── demo.ps1                     # Kịch bản demo dòng lệnh PowerShell
│   ├── measure-latency.ps1          # Script đo kiểm độ trễ API dưới tải cạnh tranh CPU (noisy neighbor)
│   └── plot-latency.py              # Script vẽ biểu đồ boxplot từ dữ liệu đo kiểm
├── evidence/                        # Minh chứng kết quả thực tế (acceptance matrix, transcripts, latency CSVs)
├── docs/                            # Biểu đồ hiệu năng & tài liệu vận hành SRE
│   ├── INCIDENT_RUNBOOK.md          # Sổ tay xử lý sự cố (Kyverno Admission, NetworkPolicy, Quota/OOMKilled)
│   └── latency-boxplot.png          # Biểu đồ phân tích độ trễ benchmark (kèm latency-boxplot-control.png)
├── limitrange-team-*.yaml           # LimitRange cho từng tenant namespace
├── resourcequota-team-*.yaml        # ResourceQuota cho từng tenant namespace
├── shared-resourcequota.yaml        # ResourceQuota cho namespace team-shared
├── network-policy-deny-all.yaml     # Zero-Trust Default-Deny NetworkPolicy (Ingress & Egress)
├── network-policy-allow-shared.yaml # NetworkPolicy cho phép DNS & truy cập PostgreSQL/Redis trong team-shared
├── networkpolicy-team-*.yaml        # NetworkPolicy cho phép traffic nội bộ & Prometheus scrape từng tenant
├── rbac-team-*.yaml                 # ServiceAccount, Role & RoleBinding phân quyền tối thiểu theo tenant
├── DEVELOPER_ONBOARDING.md          # Tài liệu hướng dẫn triển khai chi tiết từng bước
└── REPORT.md                        # Báo cáo phân tích kỹ thuật, mô hình bảo mật & giới hạn hệ thống
```

---

## 4. Kết quả kiểm thử & Đo kiểm hiệu năng (Benchmark)

### 4.1. Ma trận kiểm thử chấp nhận (Acceptance Test Matrix)

Toàn bộ cơ chế bảo mật và cô lập được xác minh tự động bằng `scripts/validate-platform.ps1`. Kết quả ghi nhận tại [`evidence/acceptance-test-matrix.csv`](evidence/acceptance-test-matrix.csv) (transcript đầy đủ tại [`evidence/acceptance-test-run-2026-11-06-transcript.log`](evidence/acceptance-test-run-2026-11-06-transcript.log)) đạt **31/31 PASS (0 lỗi)**:

| Nhóm kiểm thử | Mã ca kiểm thử | Số ca | Kết quả nổi bật | Trạng thái |
|---|---|---:|---|---|
| **Namespace** | `TC-01` – `TC-03` | 3/3 | Cả 3 namespace `team-dev-a/b/c` hoạt động (`Active`) với Pod Security `restricted` | PASS |
| **ResourceQuota** | `TC-04` – `TC-06`, `TC-26` – `TC-28` | 6/6 | Thực thi `team-quota`; chặn vượt CPU (`1.2c > 1c`), RAM (`1.2Gi > 1Gi`), ConfigMap (`> 10`) | PASS |
| **LimitRange** | `TC-29` – `TC-30` | 2/2 | Chặn container limit vượt trần (`600m > 500m`); tự gán default `100m/128Mi` & `250m/256Mi` | PASS |
| **RBAC** | `TC-07` – `TC-12` | 6/6 | Đúng phân quyền từng tenant; chặn tạo raw Pod, chặn xóa Service/Deployment trái phép, chặn đọc Secret chéo | PASS |
| **Workload & Data Isolation** | `TC-13` – `TC-18` | 6/6 | API A/B khỏe (`postgres: 1`); truy cập chéo PostgreSQL trả `permission denied`, Redis trả `NOPERM` | PASS |
| **Zero-Trust NetworkPolicy** | `TC-19` – `TC-22` | 4/4 | Traffic nội bộ trả `HTTP 200`; TCP chéo tenant bị chặn (DNS resolved + Ready endpoint + `errno 111`) | PASS |
| **Admission / Policy-as-Code** | `TC-23` – `TC-25` | 3/3 | Kyverno chặn tag `:latest` & registry chưa duyệt; PSA `restricted` + Kyverno chặn container `root` | PASS |
| **FinOps / CPU Pressure** | `TC-31` | 1/1 | 4/4 worker tải CPU đồng vị trí trên cùng node; Team B P95 `78.98 ms` -> `95.45 ms` (`+20.9% <= 25%`), `0` lỗi | PASS |

---

### 4.2. Đo kiểm hiệu năng & Tác động Noisy Neighbor (Latency Benchmark)

Để đánh giá hiệu quả giới hạn tài nguyên trước hiện tượng **Noisy Neighbor**, độ trễ end-to-end của `team-b-api` (bao gồm truy vấn PostgreSQL và Redis) được đo trực tiếp bên trong pod trên node `k3d-caas-cluster-agent-1`, đồng vị trí (colocated) với **4 pod `cpu-pressure`** của Team A (`request 200m / limit 250m` mỗi pod, bị chặn tổng ở `1 CPU` bởi quota):

- **Quy mô đo:** 5 lượt × 100 mẫu mỗi kịch bản = **500 mẫu/kịch bản** (loại 5 warm-up requests, đan xen thứ tự baseline/có tải, nghỉ cooldown 20s giữa các pha).
- **Đối chứng A/A:** Thực hiện thêm 5 lượt không tải ([`evidence/latency-benchmark-control.csv`](evidence/latency-benchmark-control.csv)) để đo biên độ nhiễu tự nhiên của môi trường local.

#### Kết quả tổng hợp (500 mẫu/kịch bản — nguồn: [`evidence/latency-benchmark.csv`](evidence/latency-benchmark.csv))

| Thí nghiệm | Kịch bản | Số mẫu | Avg (ms) | Median (ms) | P95 (ms) | Max (ms) | Lỗi |
|---|---|---:|---:|---:|---:|---:|---:|
| **Chính (Colocated Load)** | `baseline` (Không tải) | 500 | 21.59 | 20.69 | 29.68 | 86.77 | 0 |
| **Chính (Colocated Load)** | `cpu_load` (Team A tải CPU) | 500 | 21.22 | 19.87 | 30.54 | 77.89 | 0 |
| **Đối chứng A/A** | `baseline` (Không tải lượt 1) | 500 | 18.49 | 17.07 | 26.38 | 55.50 | 0 |
| **Đối chứng A/A** | `second_no_load` (Không tải lượt 2) | 500 | 19.41 | 17.77 | 27.34 | 75.19 | 0 |

#### Chi tiết theo từng lượt đo (Thí nghiệm chính)

| Lượt (`run_id`) | Baseline Avg (ms) | CPU Load Avg (ms) | Baseline P95 (ms) | CPU Load P95 (ms) | Lỗi |
|---|---:|---:|---:|---:|---:|
| Run 1 | 17.56 | 18.62 | 22.58 | 22.93 | 0 |
| Run 2 | 20.97 | 21.18 | 29.41 | 29.13 | 0 |
| Run 3 | 19.54 | 20.05 | 27.34 | 28.44 | 0 |
| Run 4 | 24.30 | 24.60 | 29.60 | 35.32 | 0 |
| Run 5 | 25.59 | 21.64 | 34.67 | 27.95 | 0 |

![Phân bố độ trễ API Team B theo từng lượt đo (Baseline vs CPU Load)](docs/latency-boxplot.png)

> **Nhận định kỹ thuật:** Ở mức tải CPU bị trần bởi `ResourceQuota`/`LimitRange`, độ trễ trung bình gộp của Team B không tăng (`21.22 ms` so với `21.59 ms`), P95 chỉ chênh `+2.9%` (`30.54 ms` so với `29.68 ms`) và `0` request lỗi — nằm trong biên độ dao động tự nhiên của thí nghiệm đối chứng A/A (`+5.0%` Avg, `+3.6%` P95). Kết quả xác nhận quota và CPU limits giảm thiểu đáng kể tác động CPU noisy neighbor; tuy nhiên trong môi trường production có tenant không tin cậy, cần bổ sung cô lập mức node pool hoặc sandbox runtime (`gVisor`/`Kata Containers`) vì Namespace vẫn dùng chung Linux kernel, disk I/O và network của node.

---

## 5. Hướng dẫn triển khai & Kiểm thử nhanh

### 5.1. Yêu cầu môi trường & Phiên bản công nghệ

| Thành phần | Phiên bản tham chiếu |
|---|---|
| Kubernetes (`k3s` trong `k3d`) | `v1.35.5+k3s1` |
| `k3d` / `Docker` | `v5.9.0` / `29.8.2` |
| `kubectl` / `Helm` | `v1.36.1` / `v4.3.1` |
| Kyverno (Helm chart) | `3.9.2` (Kyverno `v1.19.2`) |
| `kube-prometheus-stack` (Helm chart) | `92.14.0` |

### 5.2. Khởi tạo nhanh hạ tầng

Chi tiết đầy đủ từng bước (tạo Secret ngẫu nhiên, build & import API image, cài Prometheus/Grafana) xem tại [`DEVELOPER_ONBOARDING.md`](DEVELOPER_ONBOARDING.md). Tóm tắt luồng triển khai chính:

```powershell
# 1. Tạo cụm Kubernetes đa node bằng k3d (1 server + 2 agents)
k3d cluster create caas-platform --servers 1 --agents 2
kubectl get nodes

# 2. Khởi tạo Tenant Namespaces, LimitRange, ResourceQuota & Default ServiceAccounts
kubectl apply -f namespaces/tenants.yaml
kubectl apply -f limitrange-team-a.yaml -f limitrange-team-b.yaml -f limitrange-team-c.yaml
kubectl apply -f resourcequota-team-a.yaml -f resourcequota-team-b.yaml -f resourcequota-team-c.yaml
kubectl apply -f shared-resourcequota.yaml
kubectl apply -f security/default-serviceaccounts.yaml

# 3. Áp dụng Zero-Trust NetworkPolicies (mở ngoại lệ trước, bật default-deny sau) & RBAC
kubectl apply -f networkpolicy-team-a.yaml -f networkpolicy-team-b.yaml -f networkpolicy-team-c.yaml
kubectl apply -f network-policy-allow-shared.yaml -f network-policy-deny-all.yaml
kubectl apply -f rbac-team-a.yaml -f rbac-team-b.yaml -f rbac-team-c.yaml

# 4. Cài đặt Kyverno & áp dụng Policy-as-Code
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm upgrade --install kyverno kyverno/kyverno --version 3.9.2 `
  --namespace kyverno --create-namespace --values kyverno/values.yaml --wait --timeout 10m
kubectl apply -f kyverno/policies.yaml
```

*(Sau đó tiếp tục bước tạo Secret PostgreSQL/Redis, deploy workloads trong `manifests/apps/` và cài stack giám sát trong `monitoring/` theo [`DEVELOPER_ONBOARDING.md`](DEVELOPER_ONBOARDING.md).)*

### 5.3. Kiểm thử tự động (Acceptance Suite & Interactive Web UI)

1. **Chạy toàn bộ Acceptance Test Suite (`scripts/validate-platform.ps1`):**
   ```powershell
   # Chạy 30 ca kiểm thử nền tảng (Namespace, Quota, LimitRange, RBAC, NetworkPolicy, Admission, Data Isolation)
   .\scripts\validate-platform.ps1

   # Chạy đầy đủ 31 ca kiểm thử (bao gồm bài test tải CPU noisy neighbor có kiểm soát)
   .\scripts\validate-platform.ps1 -IncludeCpuLoad
   ```

2. **Khởi chạy giao diện Web kiểm thử tương tác (`scripts/demo_ui.py`):**
   ```powershell
   # Chỉ sử dụng thư viện chuẩn Python — tự mở trình duyệt tại http://localhost:8765
   python scripts/demo_ui.py
   ```
   Giao diện cho phép chạy riêng từng nhóm kiểm chứng (Cluster, Quota/LimitRange, RBAC, Admission/Kyverno, NetworkPolicy, Data Isolation, Monitoring) hoặc nhấn **Chạy tất cả**, đồng thời hỗ trợ mở nhanh port-forward tới các Tenant API và Grafana.

3. **Kiểm tra Policy-as-Code cục bộ / CI:**
   Mỗi `push` và `pull_request` lên nhánh `main` đều tự động kích hoạt workflow [`.github/workflows/policy-check.yml`](.github/workflows/policy-check.yml) để kiểm tra schema Kubernetes bằng `kubeconform` và kiểm chứng luật Kyverno trên cả manifest hợp lệ lẫn manifest vi phạm.

### 5.4. Tài liệu vận hành & Workload tham chiếu

- **Workload mẫu chuẩn sản xuất:** [`manifests/apps/movie-streaming-workload.yaml`](manifests/apps/movie-streaming-workload.yaml) — Deployment + ClusterIP Service cho ứng dụng web PHP trong `team-dev-a` (non-root, `readOnlyRootFilesystem`, HTTP `livenessProbe`/`readinessProbe` tới `/api/health.php`, tuân thủ `kyverno/policies.yaml` và `LimitRange`/`ResourceQuota`).
- **Sổ tay xử lý sự cố (SRE Runbook):** [`docs/INCIDENT_RUNBOOK.md`](docs/INCIDENT_RUNBOOK.md) — Hướng dẫn chẩn đoán và khắc phục 3 nhóm sự cố thực tế: *Kyverno Admission Rejection*, *Zero-Trust NetworkPolicy Isolation Failure*, và *ResourceQuota / LimitRange Exhaustion (`OOMKilled` / `Pending`)*.
- **Tài liệu mở rộng:** [`DEVELOPER_ONBOARDING.md`](DEVELOPER_ONBOARDING.md) (hướng dẫn triển khai chi tiết) và [`REPORT.md`](REPORT.md) (phân tích kỹ thuật & giới hạn hệ thống).

### 5.5. Dọn dẹp tài nguyên cục bộ

```powershell
# Tạm dừng cụm
k3d cluster stop caas-platform

# Hoặc xóa hoàn toàn cụm để giải phóng tài nguyên
k3d cluster delete caas-platform
```
