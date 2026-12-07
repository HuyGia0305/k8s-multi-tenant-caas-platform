# Incident & Troubleshooting Runbook — Multi-Tenant Kubernetes CaaS Platform

Tài liệu quy trình xử lý sự cố vận hành (**SRE Runbook**) cho nền tảng Multi-Tenant Kubernetes CaaS. Mỗi kịch bản được xây dựng trực tiếp dựa trên cấu hình thực tế của cụm (`namespaces/tenants.yaml`, `kyverno/policies.yaml`, `network-policy-*.yaml`, `resourcequota-team-*.yaml`, `limitrange-team-*.yaml`) và các manifest kiểm thử trong `examples/`.

---

## Kiểm tra nhanh trước khi chẩn đoán (Pre-Flight Triage)

Luôn xác nhận đúng `kube-context` và tình trạng node/control plane trước khi thao tác:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get ns team-dev-a team-dev-b team-dev-c team-shared kyverno monitoring
```

---

## Kịch bản 1: Admission Policy Rejection (Kyverno & Pod Security Admission)

### 1. Triệu chứng (Symptoms)
- Lệnh `kubectl apply -f <manifest>` thất bại ngay lập tức với mã lỗi non-zero và thông báo từ admission webhook:
  - `Error from server: error when creating "...": admission webhook "validate.kyverno.svc-fail" denied the request: resource Pod/team-dev-a/... was blocked due to the following policies`
  - Hoặc `violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false / runAsNonRoot != true / seccompProfile...`
- Đối với `Deployment`: `kubectl apply` có thể thành công ở mức tạo object `Deployment` (nếu chỉ kiểm tra ở mức Pod), nhưng số bản sao không lên (`READY 0/2`) và `ReplicaSet` không tạo được Pod mới.

### 2. Lệnh chẩn đoán (Diagnostic Commands)

```bash
# 1. Xem sự kiện gần nhất trong namespace bị ảnh hưởng (ví dụ team-dev-a)
kubectl -n team-dev-a get events --sort-by='.lastTimestamp' | tail -n 25

# 2. Kiểm tra lý do ReplicaSet không tạo được Pod (FailedCreate)
kubectl -n team-dev-a describe deployment <deployment-name>
kubectl -n team-dev-a get rs -o wide
kubectl -n team-dev-a describe rs <replicaset-name>

# 3. Kiểm tra trạng thái ClusterPolicy của Kyverno và log admission controller
kubectl get clusterpolicy tenant-image-policy -o wide
kubectl describe clusterpolicy tenant-image-policy
kubectl -n kyverno get pods
kubectl -n kyverno logs -l app.kubernetes.io/component=admission-controller --tail=50

# 4. Kiểm tra nhãn Pod Security Admission trên namespace
kubectl get namespace team-dev-a --show-labels

# 5. Tái lập và kiểm tra cục bộ manifest trước khi áp dụng lên cụm (Policy-as-Code)
kyverno apply kyverno/policies.yaml --resource examples/admission-root.yaml
kyverno apply kyverno/policies.yaml --resource examples/admission-latest.yaml
kyverno apply kyverno/policies.yaml --resource examples/admission-untrusted-registry.yaml
```

### 3. Nguyên nhân gốc rễ (Root Cause)
Namespace tenant (`team-dev-a`, `team-dev-b`, `team-dev-c`) đồng thời áp dụng hai lớp kiểm soát ở chế độ **Enforce**: **Pod Security Admission (`restricted`)** trong `namespaces/tenants.yaml` và **`ClusterPolicy/tenant-image-policy`** trong `kyverno/policies.yaml`. Ba nguyên nhân phổ biến nhất tương ứng với các ca kiểm thử trong `examples/`:

| Manifest minh họa | Luật bị vi phạm | Nguyên nhân chi tiết |
|---|---|---|
| `examples/admission-root.yaml` | `require-container-hardening-and-resources` & PSA `restricted` | Container cấu hình `runAsNonRoot: false` và `runAsUser: 0` (chạy dưới quyền `root`). |
| `examples/admission-latest.yaml` | `require-approved-registry-and-version` | Image `docker.io/library/busybox:latest` sử dụng tag mutable `:latest`, bị biểu thức CEL `!c.image.matches('^.*:latest$')` chặn. |
| `examples/admission-untrusted-registry.yaml` | `require-approved-registry-and-version` | Image `quay.io/example/unapproved:v1` không thuộc danh sách registry allowlist (`docker.io/library/`, `docker.io/nginxinc/`, `docker.io/mccutchen/`, `ghcr.io/team10/`, `registry.k8s.io/`). |

Ngoài ra, mọi container (và `initContainers`) thiếu `allowPrivilegeEscalation: false`, thiếu `capabilities.drop: ["ALL"]`, hoặc không khai báo đủ 4 trường `resources.requests/limits` (`cpu` và `memory`) đều bị từ chối.

### 4. Cách khắc phục & Phòng ngừa (Remediation)
1. **Khắc phục manifest vi phạm:**
   - Ghim image bằng tag phiên bản cụ thể hoặc `@sha256:` digest từ registry được duyệt (ví dụ: `docker.io/library/php:8.3.14-cli-alpine`).
   - Bổ sung đầy đủ hardening ở cả Pod và Container `securityContext` (tham chiếu mẫu chuẩn tại `manifests/apps/movie-streaming-workload.yaml` và `manifests/apps/team-a.yaml`):
     ```yaml
     spec:
       automountServiceAccountToken: false
       securityContext:
         runAsNonRoot: true
         runAsUser: 10001
         seccompProfile:
           type: RuntimeDefault
       containers:
         - name: app
           image: docker.io/library/busybox:1.36.1
           resources:
             requests: { cpu: 100m, memory: 128Mi }
             limits: { cpu: 300m, memory: 256Mi }
           securityContext:
             runAsNonRoot: true
             allowPrivilegeEscalation: false
             capabilities:
               drop: ["ALL"]
     ```
2. **Kiểm tra lại trước khi apply:**
   ```bash
   kyverno apply kyverno/policies.yaml --resource <fixed-manifest.yaml>
   kubectl apply -f <fixed-manifest.yaml>
   ```
3. **Phòng ngừa:** Không tắt `validationFailureAction: Enforce` để xử lý sự cố. Luôn chạy pipeline Policy-as-Code CI (`.github/workflows/policy-check.yml`) trên mọi Pull Request để phát hiện sớm vi phạm trước khi deploy vào cụm.

---

## Kịch bản 2: Zero-Trust Network Isolation Failure (NetworkPolicy)

### 1. Triệu chứng (Symptoms)
- API hoặc ứng dụng web trong `team-dev-a`/`team-dev-b` trả về `HTTP 503` khi gọi tới PostgreSQL (`shared-postgres.team-shared.svc.cluster.local:5432`) hoặc Redis (`shared-redis.team-shared.svc.cluster.local:6379`).
- Kết nối TCP giữa các service gặp `Connection refused (errno 111)`, `Operation timed out`, hoặc lỗi phân giải tên miền (`Temporary failure in name resolution` / `bad address`).
- Prometheus không scrape được endpoint `/metrics` trên cổng `8080` (`context deadline exceeded` trên target).

### 2. Lệnh chẩn đoán (Diagnostic Commands)

```bash
# 1. Kiểm tra danh sách NetworkPolicy đang hiệu lực trên toàn cụm
kubectl get networkpolicy -A
kubectl -n team-dev-a describe networkpolicy
kubectl -n team-shared describe networkpolicy

# 2. Xác minh nhãn Namespace và Pod (selector của NetworkPolicy phụ thuộc chính xác vào các nhãn này)
kubectl get ns team-dev-a team-dev-b team-dev-c team-shared kube-system monitoring --show-labels
kubectl -n team-shared get pods --show-labels
kubectl -n kube-system get pods -l k8s-app=kube-dns --show-labels

# 3. Xác minh Service đích thực sự có EndpointSlice Ready (tránh nhầm lỗi app crash với lỗi NetworkPolicy)
kubectl -n team-shared get endpointslices
kubectl -n team-dev-a get endpointslices

# 4. Triển khai Pod smoke test đạt chuẩn bảo mật từ examples/network-smoke.yaml
kubectl apply -f examples/network-smoke.yaml
kubectl -n team-dev-a wait --for=condition=Ready pod/network-client-a --timeout=60s

# 5. Kiểm tra DNS và kết nối cùng namespace (kỳ vọng: HTTP 200)
kubectl -n team-dev-a exec pod/network-client-a -- nslookup shared-postgres.team-shared.svc.cluster.local
kubectl -n team-dev-a exec pod/network-client-a -- wget -T 3 -qO- http://nginx-a:8080/

# 6. Kiểm tra egress được phép tới PostgreSQL (5432) và Redis (6379) trong team-shared (kỳ vọng: exit 0)
kubectl -n team-dev-a exec pod/network-client-a -- nc -z -w 3 shared-postgres.team-shared.svc.cluster.local 5432
kubectl -n team-dev-a exec pod/network-client-a -- nc -z -w 3 shared-redis.team-shared.svc.cluster.local 6379

# 7. Xác nhận cô lập chéo tenant vẫn hoạt động (kỳ vọng: bị chặn / timeout hoặc errno 111)
kubectl -n team-dev-a exec deployment/team-a-api -- \
  python -c "import socket; s=socket.socket(); s.settimeout(3); print(s.connect_ex(('team-b-api.team-dev-b.svc.cluster.local', 8080)))"

# 8. Dọn dẹp Pod smoke test sau khi hoàn tất chẩn đoán
kubectl delete -f examples/network-smoke.yaml
```

### 3. Nguyên nhân gốc rễ (Root Cause)
Nền tảng áp dụng chính sách **Zero-Trust Default-Deny** (`network-policy-deny-all.yaml`) chặn toàn bộ `Ingress` và `Egress` ở cả 3 namespace tenant và `team-shared`. Các nguyên nhân phổ biến gây mất kết nối:
1. **Thiếu chính sách ngoại lệ (Allowlist):** Đã áp dụng `network-policy-deny-all.yaml` nhưng chưa áp dụng (hoặc bị xóa mất) `network-policy-allow-shared.yaml` hoặc `networkpolicy-team-{a,b,c}.yaml`.
2. **Sai lệch nhãn (`selector` mismatch):**
   - `network-policy-allow-shared.yaml` cho phép egress dựa trên `kubernetes.io/metadata.name: kube-system` + `k8s-app: kube-dns` (cổng `53`), và `kubernetes.io/metadata.name: team-shared` + `app: shared-postgres` (`5432`) / `app: shared-redis` (`6379`).
   - Ở chiều `Ingress` trong `team-shared`, `allow-dev-to-postgres` và `allow-dev-to-redis` chỉ cho phép nguồn từ `[team-dev-a, team-dev-b, team-dev-c]`. Nếu một tenant mới hoặc Pod shared thiếu nhãn `app: shared-postgres` / `app: shared-redis`, kết nối sẽ bị chặn âm thầm.
3. **Sai cổng lắng nghe:** `networkpolicy-team-a.yaml` mở ingress từ Prometheus (`monitoring` / `app.kubernetes.io/name: prometheus`) riêng cho `TCP 8080`. Nếu workload đổi sang cổng khác mà không cập nhật policy, scrape sẽ fail.
4. **Hành vi bảo mật có chủ đích (False Alarm):** Kết nối chéo giữa `team-dev-a` và `team-dev-b` bị từ chối (`errno 111`) là hành vi mong đợi của ranh giới Zero-Trust, không phải sự cố.

### 4. Cách khắc phục & Phòng ngừa (Remediation)
1. **Áp dụng lại đầy đủ bộ allowlist trước, giữ nguyên `default-deny-all`:**
   ```bash
   kubectl apply -f networkpolicy-team-a.yaml
   kubectl apply -f networkpolicy-team-b.yaml
   kubectl apply -f networkpolicy-team-c.yaml
   kubectl apply -f network-policy-allow-shared.yaml
   kubectl apply -f network-policy-deny-all.yaml
   ```
2. **Bổ sung nhãn đúng cho Pod/Service:** Nếu triển khai workload mới cần nhận traffic hoặc truy cập dịch vụ dùng chung, đảm bảo các nhãn `app` và `containerPort` khớp với các `NetworkPolicy` hiện hành.
3. **Không dùng biện pháp phá bỏ ranh giới bảo mật:** Tuyệt đối **không** xóa `default-deny-all` để xử lý tạm. Mọi ngoại lệ mới phải được khai báo tường minh theo nguyên tắc đặc quyền tối thiểu (đúng `namespaceSelector`, `podSelector`, `protocol`, `port`).
4. **Xác minh hồi quy:** Chạy `examples/network-smoke.yaml` (dọn dẹp ngay sau khi test) và xác nhận các ca `TC-19` đến `TC-22` đạt `PASS` qua `.\scripts\validate-platform.ps1` (lưu ý: không dùng `ping`/ICMP vì NetworkPolicy không đảm bảo chặn ICMP).

---

## Kịch bản 3: Resource Quota & LimitRange Exhaustion (`OOMKilled` / `Pending`)

### 1. Triệu chứng (Symptoms)
- **Từ chối ngay tại admission (Quota / LimitRange):** `kubectl apply` hoặc `ReplicaSet` báo lỗi:
  - `forbidden: exceeded quota: team-quota, requested: requests.memory=1200Mi, used: requests.memory=192Mi, limited: requests.memory=1Gi` (khi áp dụng `examples/quota-memory-exceeded.yaml`)
  - Hoặc `maximum cpu usage per Container is 500m, but limit is 600m` (khi áp dụng `examples/limitrange-too-large.yaml`)
- **Pod kẹt ở trạng thái `Pending`:** Scheduler không tìm được node thỏa mãn tài nguyên hoặc ràng buộc `podAffinity` (như trong `examples/cpu-pressure.yaml`).
- **Pod bị `OOMKilled` / `CrashLoopBackOff`:** Container bị nhân Linux chấm dứt đột ngột với `Reason: OOMKilled`, `Exit Code: 137`, số lần `RESTARTS` tăng liên tục.
- **Suy giảm độ trễ / CPU Throttling:** Ứng dụng phản hồi chậm do container chạm trần `limits.cpu` (ví dụ 4 worker `cpu-pressure` chạm trần `250m` mỗi Pod).

### 2. Lệnh chẩn đoán (Diagnostic Commands)

```bash
# 1. Kiểm tra tỷ lệ sử dụng ResourceQuota (Used vs Hard) và LimitRange của namespace
kubectl -n team-dev-a describe resourcequota team-quota
kubectl -n team-dev-a describe limitrange container-limits

# 2. Liệt kê trạng thái, số lần restart và node của tất cả Pod trong namespace
kubectl -n team-dev-a get pods -o wide

# 3. Chẩn đoán chi tiết Pod bị Pending hoặc OOMKilled (xem State, Last State, Exit Code, Events)
kubectl -n team-dev-a describe pod <pod-name>
kubectl -n team-dev-a logs <pod-name> --previous --tail=50

# 4. Xem toàn bộ cảnh báo (Warning events) liên quan đến Quota, Scheduling, OOM
kubectl -n team-dev-a get events --field-selector type=Warning --sort-by='.lastTimestamp'

# 5. Đo mức tiêu thụ CPU/Memory thực tế của các Pod (nếu metrics-server khả dụng)
kubectl top pods -n team-dev-a
kubectl top nodes
```

*(Song song đó, mở Grafana dashboard **CaaS - tài nguyên theo nhóm** qua `kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80` để đối chiếu biểu đồ `memory working set` so với `limits.memory`, mức sử dụng `quota`, và biểu đồ CPU usage theo namespace.)*

### 3. Nguyên nhân gốc rễ (Root Cause)
Mỗi tenant namespace (như `team-dev-a`) bị ràng buộc chặt bởi hai lớp kiểm soát:
- **`ResourceQuota` (`resourcequota-team-a.yaml`):** Trần tổng toàn namespace là `requests.cpu: 1`, `requests.memory: 1Gi`, `limits.cpu: 2`, `limits.memory: 2Gi`, tối đa `6 Pods`, `6 Deployments`, `8 Services`, `10 ConfigMaps`, `2 PVCs`.
- **`LimitRange` (`limitrange-team-a.yaml`):** Mỗi container phải nằm trong biên `min: 50m / 64Mi`, `max: 500m / 512Mi` (mặc định `100m/128Mi` request và `250m/256Mi` limit nếu bỏ trống).

Bốn tình huống gốc rễ thường gặp:
1. **Cạn kiệt Quota namespace:** Ví dụ `examples/quota-memory-exceeded.yaml` khai báo 3 container × `400Mi` = `1200Mi`, vượt trần `1Gi` của `team-quota`. Tương tự, triển khai `examples/cpu-pressure.yaml` (4 replicas × `200m` request = `800m` CPU, 4 Pods) khi `team-dev-a` đã có sẵn workload có thể chạm trần `1 CPU` hoặc `6 Pods`.
2. **Container vượt trần `LimitRange`:** Container khai báo `limits.cpu > 500m` hoặc `limits.memory > 512Mi` (ví dụ `examples/limitrange-too-large.yaml` đặt `600m`).
3. **`OOMKilled` (Exit Code 137):** Tiến trình trong container sử dụng RAM vượt `resources.limits.memory` (ví dụ rò rỉ bộ nhớ hoặc đặt limit quá thấp so với peak traffic), khiến cgroup OOM killer buộc dừng container.
4. **Scheduler `Pending`:** Node không đủ CPU/RAM còn trống hoặc ràng buộc `podAffinity` (như `examples/cpu-pressure.yaml` yêu cầu chạy cùng node với `team-b-api`) không tìm thấy pod mục tiêu ở trạng thái Ready.

### 4. Cách khắc phục & Phòng ngừa (Remediation)
1. **Giải phóng ngay quota bị chiếm dụng bởi workload thừa hoặc bài test tải:**
   ```bash
   # Gỡ bỏ workload gây áp lực tải (nếu còn sót từ bài kiểm thử)
   kubectl delete -f examples/cpu-pressure.yaml --ignore-not-found

   # Xóa các Pod lỗi / Completed / smoke test còn tồn đọng
   kubectl -n team-dev-a delete pod --field-selector=status.phase=Failed
   kubectl -n team-dev-a delete pod --field-selector=status.phase=Succeeded
   ```
2. **Điều chỉnh (Right-sizing) tài nguyên workload:**
   - Rà soát `requests`/`limits` và `replicas` của Deployment đảm bảo mỗi container nằm trong `[50m..500m]` CPU và `[64Mi..512Mi]` RAM, tổng namespace dưới ngưỡng `team-quota`.
   - Với `OOMKilled`: kiểm tra log trước khi crash (`kubectl logs --previous`) để loại trừ memory leak trước; nếu ứng dụng thực sự cần thêm RAM, tăng `limits.memory` trong phạm vi `LimitRange` (`<= 512Mi`) hoặc gửi yêu cầu thay đổi capacity kèm số liệu Prometheus để Platform Engineer cân đối lại `resourcequota-team-*.yaml` / `limitrange-team-*.yaml` theo tổng năng lực cụm.
3. **Phòng ngừa:**
   - Thiết lập alert trên Prometheus khi tỷ lệ `Used/Hard` của `ResourceQuota` vượt **80%**, hoặc khi có container kết thúc với `reason="OOMKilled"`.
   - Luôn chạy benchmark chịu tải có kiểm soát (`.\scripts\validate-platform.ps1 -IncludeCpuLoad` hoặc `scripts/measure-latency.ps1`) trước khi nâng tải production và không bỏ qua `requests`/`limits`.
