# Báo cáo Kiến trúc & Phân tích Kỹ thuật — Multi-Tenant Kubernetes CaaS Platform

**Dự án:** Nền tảng Multi-Tenant Container-as-a-Service (CaaS) với Resource Isolation, Zero-Trust NetworkPolicy & Kyverno Policy-as-Code  
**Môi trường kiểm thử tham chiếu:** Windows / Docker Desktop, k3d, Kubernetes `v1.35.5+k3s1`, 1 server + 2 agents  
**Ngày ghi nhận benchmark:** 27-10-2026 (Acceptance full run: 06-11-2026)

## 1. Bài toán thiết kế và kết luận

**Bài toán:** Một cụm Kubernetes dùng chung cần những lớp kiểm soát nào để nhiều nhóm phát triển (**Tenant A, B, C**) có thể tự triển khai workload mà không ảnh hưởng đến tài nguyên, dữ liệu hay bảo mật của nhau?

Kiến trúc áp dụng mô hình **Defense-in-Depth** kết hợp:
- Namespace tách biệt theo tenant kết hợp nhãn **Pod Security Admission (`restricted`)**;
- **ResourceQuota** và **LimitRange** chống cạn kiệt tài nguyên và giảm tác động noisy neighbor;
- **RBAC tối thiểu (Least Privilege)** và tắt auto-mount ServiceAccount token;
- **Zero-Trust NetworkPolicy** (`default-deny` cả Ingress/Egress, mở allowlist tối thiểu);
- **Policy-as-Code** với **Kyverno** (CEL expressions, chế độ `Enforce`) và CI Policy Gate (`kubeconform` + `kyverno` CLI);
- Cô lập dữ liệu ở lớp **PostgreSQL role/database riêng** và **Redis ACL theo key prefix**, cùng giám sát tập trung **Prometheus/Grafana**.

**Lưu ý kiến trúc quan trọng:** Không một lớp đơn lẻ nào tự tạo ranh giới bảo mật cứng. `ResourceQuota` không dành riêng CPU vật lý, `NetworkPolicy` phụ thuộc CNI hỗ trợ thực thi, và multi-tenancy ở cấp Namespace vẫn dùng chung Linux kernel, node và control plane. Thử nghiệm tải có kiểm soát xác nhận quota chặn tốt các yêu cầu vượt ngưỡng và phép đo độ trễ (5 lượt × 100 mẫu, kèm đối chứng A/A) không ghi nhận suy giảm vượt mức nhiễu đo tự nhiên.

## 2. Kiến trúc và workload

```text
Người vận hành / Helm / GitOps CI
  ├── kube-prometheus-stack (namespace monitoring)
  │     ├── Prometheus + kube-state-metrics + Node Exporter
  │     └── Grafana: dashboard tài nguyên theo tenant namespace
  ├── Kyverno (namespace kyverno)
  │     └── ClusterPolicy: allowlist image, securityContext, requests/limits
  └── Kubernetes Control Plane (k3d / Docker Desktop)
        ├── team-dev-a: team-a-api, nginx-a, movie-streaming-web
        ├── team-dev-b: team-b-api, httpbin-b
        ├── team-dev-c: team-c-web
        └── team-shared: shared-postgres (PVC local-path) + shared-redis
```

Ba namespace `team-dev-a`, `team-dev-b`, `team-dev-c` đại diện cho ba tenant phát triển; `team-shared` vận hành dịch vụ dữ liệu dùng chung. Các namespace nền tảng `monitoring` và `kyverno` được tách biệt hoàn toàn để không chiếm dụng quota của tenant.

Các API Python A/B được build cục bộ và import vào cụm với `imagePullPolicy: Never`, đặt tên tag khớp với prefix registry allowlist trong `kyverno/policies.yaml` (chỉ nhằm phục vụ kiểm thử allowlist cục bộ, không đồng nghĩa image đã được đẩy lên public registry). Ngoài ra, `manifests/apps/movie-streaming-workload.yaml` minh họa một workload web PHP chuẩn sản xuất sử dụng image công khai đã ghim phiên bản bất biến (`docker.io/library/php:8.3.14-cli-alpine`), `readOnlyRootFilesystem: true`, non-root và HTTP `livenessProbe`/`readinessProbe`.

## 3. Cơ chế nền tảng & Ranh giới cô lập

### CaaS, runtime và control plane
Container-as-a-Service (CaaS) cung cấp API tiêu chuẩn hóa để các nhóm ứng dụng triển khai container trên hạ tầng do nền tảng quản lý. Kubernetes API Server tiếp nhận và xác thực yêu cầu; Scheduler chọn node; Controller đối chiếu trạng thái mong muốn với trạng thái thực; `kubelet` làm việc với container runtime (`containerd`) để khởi chạy Pod. Namespace, RBAC, quota, NetworkPolicy và admission controller tạo nên **soft multi-tenancy** ở lớp điều phối Kubernetes, không phải máy ảo tách biệt phần cứng.

### Request, Limit, Quota, Scheduling, Eviction & Noisy Neighbor
- **Request:** Lượng tài nguyên đảm bảo dùng cho bước scheduling; tổng request vượt khả năng node sẽ khiến Pod ở trạng thái `Pending`.
- **Limit CPU / Memory:** CPU limit giới hạn thời gian CPU (có thể gây CPU throttling); Memory limit là ngưỡng cứng (vượt ngưỡng sẽ bị kernel OOM-killer dừng với `Exit Code 137 / OOMKilled`).
- **ResourceQuota:** Áp trần tổng requests/limits và số lượng object trong namespace tại thời điểm admission.
- **LimitRange:** Khống chế ngưỡng `min`/`max` từng container và tự động gán `defaultRequest`/`default` nếu manifest bỏ trống.
- **Eviction & Noisy Neighbor:** Khi node chịu áp lực tài nguyên, kubelet eviction dựa trên QoS class và mức vượt request chứ không theo công bằng từng tenant. CPU limit hạn chế đáng kể một tenant chiếm dụng toàn bộ CPU node, nhưng không triệt tiêu hoàn toàn cạnh tranh memory bandwidth, disk I/O hay network.

Trong cấu hình chuẩn của nền tảng:
- Mỗi tenant có `requests` tối đa `1 core / 1Gi RAM`, `limits` tối đa `2 cores / 2Gi RAM`, tối đa `6 Pods`, `6 Deployments`, `8 Services`, `10 ConfigMaps`, `2 PVCs`.
- Mỗi container nằm trong biên `50m–500m` CPU và `64Mi–512Mi` RAM (mặc định `100m/128Mi` request và `250m/256Mi` limit).
- Namespace `team-shared` có `ResourceQuota` riêng (`shared-resourcequota.yaml`).

### RBAC, ServiceAccount, NetworkPolicy & Admission
- **RBAC:** Giới hạn verb và resource trong phạm vi namespace của từng `ServiceAccount`. Không Role nào được đọc `Secret`, sửa `Role`/`RoleBinding` hay thao tác chéo namespace. `security/default-serviceaccounts.yaml` tắt `automountServiceAccountToken` cho default SA ở cả ba tenant.
- **NetworkPolicy:** Thực thi lọc L3/L4 theo mô hình mặc định từ chối (`network-policy-deny-all.yaml`), kết hợp các ngoại lệ tối thiểu: DNS (`UDP/TCP 53`), lưu lượng nội bộ cùng namespace, truy cập `shared-postgres:5432` và `shared-redis:6379`, và Prometheus scrape `:8080`.
- **Admission Control:** Pod Security Admission `restricted` kết hợp Kyverno CEL policy (`kyverno/policies.yaml`) kiểm tra trước khi tạo/cập nhật workload: registry allowlist, cấm tag `:latest`, bắt buộc non-root, tắt privilege escalation, `capabilities.drop: ["ALL"]`, và khai báo đủ requests/limits.

### Registry, Provenance, Secret & Mô hình chia sẻ trách nhiệm
- Allowlist repository + version tag ngăn chặn image tùy tiện nhưng **chưa xác minh chữ ký số (Cosign), SBOM hay quét CVE**. Hệ thống production cần tích hợp private registry (như Harbor), image pinning theo `@sha256:` digest, xác minh chữ ký bằng Kyverno `verifyImages` và vulnerability scanning trong CI/CD.
- Kubernetes `Secret` được tách riêng theo namespace; PostgreSQL cấp role/database riêng (`team_a`/`caas_team_a`, `team_b`/`caas_team_b`) và Redis cấp ACL user giới hạn key prefix theo tenant. Môi trường production cần bổ sung encryption-at-rest cho etcd, External Secrets Operator (Vault / KMS) và quy trình xoay vòng secret tự động.
- **Platform Engineering** chịu trách nhiệm: namespace lifecycle, quota, admission, network baseline, observability và runbook vận hành (`docs/INCIDENT_RUNBOOK.md`). **Application Teams** chịu trách nhiệm: mã nguồn/image an toàn, right-sizing tài nguyên, cập nhật dependency, health probes và application metrics.

## 4. Bản đồ kiểm soát trong repository

| Lớp kiểm soát | Vị trí cấu hình | Vai trò chính |
|---|---|---|
| Tenant Namespaces + PSA `restricted` | `namespaces/tenants.yaml` | Phân vùng tenant và baseline bảo mật Pod |
| ResourceQuota / LimitRange | `resourcequota-team-*.yaml`, `limitrange-team-*.yaml` | Trần tổng tài nguyên/object và biên min/max/default từng container |
| Shared Services | `shared-resourcequota.yaml`, `manifests/apps/team-shared.yaml` | PostgreSQL/Redis dùng chung có quota và PVC riêng |
| ServiceAccount / RBAC | `rbac-team-*.yaml`, `security/default-serviceaccounts.yaml` | Phân quyền tối thiểu theo tenant, tắt auto-mount token |
| Zero-Trust NetworkPolicy | `network-policy-deny-all.yaml`, `networkpolicy-team-*.yaml`, `network-policy-allow-shared.yaml` | Default-deny + allowlist DNS, nội bộ, shared DB/Redis, Prometheus scrape |
| Policy-as-Code (Kyverno + CI) | `kyverno/policies.yaml`, `.github/workflows/policy-check.yml` | Thực thi luật image/hardening/resources cả trên cụm lẫn trong GitHub Actions |
| Observability | `monitoring/tenant-dashboard.yaml`, `manifests/apps/team-api-servicemonitors.yaml` | Thu thập metrics CPU/RAM/quota và HTTP request rate theo tenant |
| Kiểm thử & Vận hành | `scripts/validate-platform.ps1`, `examples/`, `docs/INCIDENT_RUNBOOK.md` | Bộ 31 acceptance tests, manifest negative/positive và sổ tay xử lý sự cố |

### Ma trận phân quyền RBAC theo Tenant

| Tenant | Deployments | Pods | Services / ConfigMaps |
|---|---|---|---|
| **Team A** | CRUD | `get`/`list`/`watch` (cấm tạo raw Pod) | CRUD |
| **Team B** | CRUD | `get`/`list`/`watch` | `get`/`list`/`watch`/`create`/`update`/`patch` (cấm xóa) |
| **Team C** | `get`/`list`/`watch`/`create`/`update`/`patch` (cấm xóa) | Không cấp quyền | `get`/`list`/`watch` |

## 5. Ma trận kiểm thử chấp nhận & Benchmark độ trễ

### 5.1. Tổng hợp ma trận kiểm thử (31/31 PASS)
Lần chạy tự động đầy đủ ngày `06-11-2026` qua `scripts/validate-platform.ps1 -IncludeCpuLoad` đạt **31/31 PASS, 0 lỗi** (chi tiết tại `evidence/acceptance-test-matrix.csv` và `evidence/acceptance-test-run-2026-11-06-transcript.log`):

| Hạng mục kiểm thử | Kết quả thực tế | Kỳ vọng | Đánh giá |
|---|---|---|---|
| 3 tenant namespaces + 3 nodes Ready | Đủ `team-dev-a/b/c`; server + 2 agents Ready | Phân vùng độc lập | PASS |
| Workload A/B/C & shared PostgreSQL/Redis | Toàn bộ Deployment Ready; API trả `postgres: 1`, Redis counter tăng | Dịch vụ hoạt động và kết nối shared đúng cổng | PASS |
| Traffic cùng namespace (`A -> nginx-a`, `B -> httpbin-b`) | `HTTP 200` | Lưu lượng nội bộ được phép | PASS |
| Kết nối TCP chéo tenant (`A <-> B`, `A -> C`) | DNS resolved, EndpointSlice Ready, TCP trả `errno 111` (`ECONNREFUSED`) | Chặn kết nối chéo tenant | PASS |
| Phân quyền RBAC khác nhau theo tenant | A cấm tạo raw Pod; B cấm xóa Service; C cấm xóa Deployment; cấm đọc Secret chéo | Least-privilege RBAC | PASS |
| Cô lập dữ liệu PostgreSQL & Redis | Truy cập chéo DB trả `permission denied`; đọc chéo Redis key trả `NOPERM` | Cô lập dữ liệu ở tầng DB/Cache | PASS |
| Admission Control (`:latest`, `quay.io`, container `root`) | Kyverno và PSA `restricted` từ chối ngay tại admission | Bảo vệ policy trước khi tạo Pod | PASS |
| Quota & LimitRange overflow + Defaulting | Chặn CPU `1.2c > 1c`, RAM `1.2Gi > 1Gi`, ConfigMap `> 10`, limit `600m > 500m`; gán default `100m/128Mi` & `250m/256Mi` | Thực thi giới hạn tài nguyên | PASS |
| Prometheus & Grafana | 2/2 tenant API targets `up=1`; Grafana sidecar nạp dashboard `200 OK` | Quan sát tài nguyên theo tenant | PASS |
| Bounded CPU pressure test (`TC-31`) | 4/4 worker đồng vị trí trên `agent-1` (`250–252m`/pod); Team B P95 `78.98 ms` -> `95.45 ms` (`+20.9% <= 25%`), `0` lỗi | Tải đồng vị trí trong ngưỡng cho phép | PASS |

### 5.2. Đo kiểm độ trễ dưới tải cạnh tranh CPU (Noisy Neighbor Benchmark)

**Phương pháp:** Độ trễ end-to-end của `team-b-api` (gồm truy vấn PostgreSQL/Redis) được đo trực tiếp bên trong pod `team-b-api` (`127.0.0.1:8080`) để loại bỏ overhead port-forward. Bốn pod `cpu-pressure` của Team A (`request 200m / limit 250m` mỗi pod) được ghim cùng node với `team-b-api` (`k3d-caas-cluster-agent-1`). Thực hiện **5 lượt × 100 mẫu/kịch bản** (bỏ 5 warm-up requests, cooldown 20s, đan xen thứ tự baseline/có tải), kèm thí nghiệm **đối chứng A/A** không tải (`evidence/latency-benchmark-control.csv`) để xác định nhiễu đo tự nhiên.

| Lượt | TB không tải (ms) | TB có tải (ms) | Tỉ lệ có tải / không tải | Tỉ lệ ở đối chứng A/A |
|---|---:|---:|---:|---:|
| 1 | 17.56 | 18.62 | 1.06 | 1.24 |
| 2 | 20.97 | 21.18 | 1.01 | 1.10 |
| 3 | 19.54 | 20.05 | 1.03 | 0.94 |
| 4 | 24.30 | 24.60 | 1.01 | 1.04 |
| 5 | 25.59 | 21.64 | 0.85 | 0.95 |

Số liệu tổng hợp (**500 mẫu mỗi kịch bản, 0 lỗi** — `evidence/latency-benchmark.csv`):

| Thí nghiệm | Kịch bản | Trung bình (ms) | Trung vị (ms) | P95 (ms) | Max (ms) |
|---|---|---:|---:|---:|---:|
| Chính | `baseline` (Không tải) | 21.59 | 20.69 | 29.68 | 86.77 |
| Chính | `cpu_load` (Có tải CPU) | 21.22 | 19.87 | 30.54 | 77.89 |
| Đối chứng A/A | `baseline` (Lượt 1) | 18.49 | 17.07 | 26.38 | 55.50 |
| Đối chứng A/A | `second_no_load` (Lượt 2) | 19.41 | 17.77 | 27.34 | 75.19 |

![Phân bố latency theo lượt](latency-boxplot.png)

**Diễn giải & Hạn chế:** Trung bình gộp khi có tải không tăng (`21.22` vs `21.59 ms`) và P95 tăng `+2.9%` (`30.54` vs `29.68 ms`), nằm hoàn toàn trong biên độ dao động của đối chứng A/A (`0.94–1.24x`). Kết quả cho thấy CPU `ResourceQuota`/`LimitRange` chặn hiệu quả tác động CPU noisy neighbor ở mức trần `1 core`. Hạn chế cần ghi nhận: môi trường k3d local chia sẻ chung một host, chưa đủ cỡ mẫu cho P99, và chưa đo cạnh tranh memory bandwidth hay disk I/O cường độ cao.

## 6. Giám sát (Observability)

Release Helm `monitoring` sử dụng `kube-prometheus-stack` (`92.14.0`) thu thập metrics từ kubelet/cAdvisor, `kube-state-metrics`, Node Exporter và `ServiceMonitor` của API A/B. Grafana dashboard **CaaS - tài nguyên theo nhóm** (`monitoring/tenant-dashboard.yaml`) theo dõi:
- CPU usage và memory working set theo namespace;
- Số lượng Pod đang chạy và tỷ lệ `Used/Hard` của `ResourceQuota`;
- HTTP request rate theo nhãn tenant của API A/B.

## 7. Hướng nâng cấp cho môi trường Production

1. **Hard Multi-Tenancy:** Với tenant không tin cậy, cô lập bằng dedicated node pool, cluster riêng (vCluster/Control Plane isolation) hoặc sandbox container runtime (`gVisor` / `Kata Containers`).
2. **Identity & Access:** Thay thế ServiceAccount mẫu bằng OIDC/SSO (Dex, Keycloak, Entra ID) ánh xạ group người dùng vào `RoleBinding`.
3. **Supply Chain Security:** Kết hợp private registry (Harbor), digest pinning, ký image bằng Cosign + Kyverno `verifyImages`, tạo SBOM và quét CVE tự động.
4. **Secret Management:** Bật etcd encryption-at-rest, tích hợp External Secrets Operator (HashiCorp Vault / AWS Secrets Manager) và tự động xoay vòng mật khẩu DB/Redis.
5. **SLO & Alerting:** Bổ sung histogram độ trễ P95/P99, PrometheusRule cảnh báo quota `> 80%`, `OOMKilled` và CPU throttling kéo dài.

## 8. Tài liệu tham khảo kỹ thuật

- Kubernetes Documentation: [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/), [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/), [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/), [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/), [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/).
- Kyverno Documentation: [Validate Policies (CEL)](https://kyverno.io/docs/policy-types/cluster-policy/validate/) và [Image Verification](https://kyverno.io/docs/policy-types/cluster-policy/verify-images/).
- Prometheus Community: [`kube-prometheus-stack`](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack).
