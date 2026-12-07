# Kubernetes Multi-Tenant CaaS Platform

[![Policy-as-Code CI](https://github.com/HuyGia0305/k8s-multi-tenant-caas-platform/actions/workflows/policy-check.yml/badge.svg)](https://github.com/HuyGia0305/k8s-multi-tenant-caas-platform/actions/workflows/policy-check.yml)

Nền tảng **Multi-Tenant Container-as-a-Service (CaaS)** trên **Kubernetes**, triển khai phòng vệ chiều sâu (**Defense-in-Depth**) gồm cô lập tài nguyên, **Least-Privilege RBAC**, **Zero-Trust NetworkPolicy**, **Kyverno Policy-as-Code**, **Prometheus/Grafana** và CI/Acceptance validation tự động.

---

## 1. Điểm nhấn kỹ thuật (Engineering Highlights)

- **Multi-Tenancy & Resource Isolation:** Tách 3 tenant (`team-dev-a`, `team-dev-b`, `team-dev-c`) + `team-shared` với **Pod Security Admission (`restricted`)**, **ResourceQuota** (`1c/1Gi` req, `2c/2Gi` lim, tối đa `6 Pods`/tenant) và **LimitRange** (`50m–500m`, `64Mi–512Mi`, auto-default `100m/128Mi`).
- **Least-Privilege RBAC & Data Isolation:** Phân quyền riêng từng `ServiceAccount`, cấm tạo raw Pod/đọc Secret chéo namespace, tắt `automountServiceAccountToken`; cô lập dữ liệu bằng **PostgreSQL role/DB riêng** và **Redis ACL** theo key prefix.
- **Zero-Trust NetworkPolicy:** Áp dụng **Default-Deny** (Ingress & Egress) trên toàn bộ tenant và `team-shared`, chỉ mở allowlist cho CoreDNS (`53`), traffic nội bộ, PostgreSQL (`5432`), Redis (`6379`) và Prometheus scrape (`8080`).
- **Policy-as-Code & CI Gate:** **Kyverno ClusterPolicy (CEL `Enforce`)** chặn `:latest`, untrusted registry, container `root` và workload thiếu `requests`/`limits`; tự động kiểm chứng qua GitHub Actions ([`policy-check.yml`](.github/workflows/policy-check.yml)) bằng `kubeconform` và `kyverno` CLI.
- **Observability & SRE Readiness:** Stack `kube-prometheus-stack` với Grafana dashboard theo tenant, workload web PHP chuẩn sản xuất ([`movie-streaming-workload.yaml`](manifests/apps/movie-streaming-workload.yaml)) và sổ tay xử lý sự cố ([`INCIDENT_RUNBOOK.md`](docs/INCIDENT_RUNBOOK.md)).

---

## 2. Kiến trúc hệ thống

```text
+-----------------------------------------------------------------------------+
|                KUBERNETES CONTROL PLANE (k3d / Docker Desktop)              |
|     API Server | Pod Security (restricted) | Kyverno CEL (Enforce)          |
+----------------------------+------------------------------+-----------------+
                             |                              |
          +------------------+------------------+           v
          |   PLATFORM: [kyverno] [monitoring]  |   +-------------------------+
          |   Prometheus + Grafana Dashboard    |   | SHARED: [team-shared]   |
          +------------------+------------------+   |  • PostgreSQL (per-DB)  |
                             | Scrape :8080         |  • Redis (per-ACL)      |
=============================v======================+============^============+
       ZERO-TRUST BOUNDARY (Default-Deny Cross-Tenant)           | TCP 5432/6379
=================================================================+============
        |                         |                         |
        v                         v                         v
+-------------------+     +-------------------+     +-------------------+
| [team-dev-a]      |  X  | [team-dev-b]      |  X  | [team-dev-c]      |
| Quota/Limit/RBAC  |<--->| Quota/Limit/RBAC  |<--->| Quota/Limit/RBAC  |
| • team-a-api      |     | • team-b-api      |     | • team-c-web      |
| • nginx-a         |     | • httpbin-b       |     |                   |
| • movie-streaming |     |                   |     |                   |
+-------------------+     +-------------------+     +-------------------+
          (X = Cross-tenant TCP traffic bị chặn bởi NetworkPolicy)
```

---

## 3. Cấu trúc thư mục

```text
k8s-multi-tenant-caas-platform/
├── .github/workflows/policy-check.yml    # CI Policy Gate: kubeconform + kyverno CLI (positive & negative)
├── apps/                                 # Mã nguồn Python API mẫu (Team A/B) phát Prometheus /metrics
├── namespaces/tenants.yaml               # 3 tenant namespaces (PSA restricted) & team-shared
├── manifests/apps/                       # Workloads, DB init, ServiceMonitors & movie-streaming-workload.yaml
├── kyverno/                              # ClusterPolicy (CEL) & Helm values cho Kyverno
├── security/default-serviceaccounts.yaml # Tắt automountServiceAccountToken cho default SA
├── monitoring/                           # kube-prometheus-stack values & Grafana tenant dashboard
├── examples/                             # Negative/positive test manifests (root, :latest, quota, CPU load)
├── scripts/                              # validate-platform.ps1 (31 tests), demo.ps1, demo_ui.py, latency scripts
├── evidence/                             # Kết quả acceptance matrix, transcripts & latency benchmark CSVs
├── docs/
│   ├── ARCHITECTURE_REPORT.md            # Báo cáo kiến trúc, ranh giới multi-tenancy & phân tích benchmark
│   ├── INCIDENT_RUNBOOK.md               # Sổ tay SRE xử lý sự cố (Kyverno, NetworkPolicy, Quota/OOMKilled)
│   └── latency-boxplot.png               # Biểu đồ boxplot độ trễ API dưới tải noisy neighbor
├── DEVELOPER_ONBOARDING.md               # Hướng dẫn triển khai chi tiết từng bước
└── *.yaml (root)                         # ResourceQuota, LimitRange, Zero-Trust NetworkPolicy & RBAC manifests
```

---

## 4. Kết quả kiểm thử & Đo kiểm hiệu năng (Benchmark)

- **Acceptance Test Matrix ([`evidence/acceptance-test-matrix.csv`](evidence/acceptance-test-matrix.csv)):** Đạt **31/31 PASS (0 lỗi)** bao phủ Namespace (`3/3`), ResourceQuota (`6/6`), LimitRange (`2/2`), RBAC (`6/6`), Workload & Data Isolation (`6/6`), Zero-Trust NetworkPolicy (`4/4`), Kyverno/PSA Admission (`3/3`) và Bounded CPU Pressure (`1/1`).
- **Noisy Neighbor Latency Isolation ([`evidence/latency-benchmark.csv`](evidence/latency-benchmark.csv)):** Đo 5 lượt × 100 mẫu (**500 mẫu/kịch bản**) trên `team-b-api` đồng vị trí (colocated) với 4 pod `cpu-pressure` của Team A (chặn trần `1 CPU` bởi quota), kèm đối chứng A/A không tải:

| Kịch bản (500 mẫu, 0 lỗi) | Avg (ms) | Median (ms) | P95 (ms) | Max (ms) |
|---|---:|---:|---:|---:|
| **Baseline** (Không tải) | 21.59 | 20.69 | 29.68 | 86.77 |
| **Colocated CPU Load** (4×250m Team A) | 21.22 | 19.87 | 30.54 | 77.89 |
| **Đối chứng A/A** (`baseline` → `second_no_load`) | 18.49 → 19.41 | 17.07 → 17.77 | 26.38 → 27.34 | 55.50 → 75.19 |

> Độ trễ trung bình không tăng và P95 chỉ chênh `+2.9%` (nằm trong biên độ nhiễu tự nhiên `+3.6%` P95 của đối chứng A/A). Xem phân tích đầy đủ và giới hạn kiến trúc tại [`docs/ARCHITECTURE_REPORT.md`](docs/ARCHITECTURE_REPORT.md).

![Phân bố độ trễ API Team B theo từng lượt đo](docs/latency-boxplot.png)

---

## 5. Quickstart (3 lệnh chính)

> Yêu cầu: Cụm Kubernetes đã khởi tạo (`Docker Desktop Kubernetes` hoặc `k3d`) cùng `kubectl` và `Helm`. Xem hướng dẫn cấu hình Secret & Helm chi tiết tại [`DEVELOPER_ONBOARDING.md`](DEVELOPER_ONBOARDING.md).

```powershell
# 1. Triển khai nền tảng cơ sở (Namespaces, Quota, LimitRange, Zero-Trust NetworkPolicy, RBAC)
kubectl apply -f namespaces/tenants.yaml -f security/default-serviceaccounts.yaml -f limitrange-team-a.yaml -f limitrange-team-b.yaml -f limitrange-team-c.yaml -f resourcequota-team-a.yaml -f resourcequota-team-b.yaml -f resourcequota-team-c.yaml -f shared-resourcequota.yaml -f networkpolicy-team-a.yaml -f networkpolicy-team-b.yaml -f networkpolicy-team-c.yaml -f network-policy-allow-shared.yaml -f network-policy-deny-all.yaml -f rbac-team-a.yaml -f rbac-team-b.yaml -f rbac-team-c.yaml

# 2. Chạy kịch bản demo tự động hoặc kiểm thử toàn bộ 31 acceptance checks
powershell -ExecutionPolicy Bypass -File .\scripts\demo.ps1 -Auto
# (Hoặc chạy full acceptance suite: .\scripts\validate-platform.ps1 -IncludeCpuLoad)

# 3. Khởi chạy giao diện Web kiểm thử tương tác (Python stdlib — http://localhost:8765)
python scripts/demo_ui.py
```

**Tài liệu chuyên sâu:** [`docs/ARCHITECTURE_REPORT.md`](docs/ARCHITECTURE_REPORT.md) · [`docs/INCIDENT_RUNBOOK.md`](docs/INCIDENT_RUNBOOK.md) · [`DEVELOPER_ONBOARDING.md`](DEVELOPER_ONBOARDING.md)
