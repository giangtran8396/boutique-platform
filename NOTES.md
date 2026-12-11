# NOTES: Lộ trình DevOps với Online Boutique

> Ghi chép theo nguyên tắc: đã làm gì, lỗi gì, sửa ra sao, vì sao.
> Cập nhật: 09/12/2026, Lab 1 buổi 3.

---

## 0. Môi trường

### Máy và công cụ

- MacBook M3 (arm64), 16GB RAM, **macOS 14** → Homebrew xếp **Tier 3**: không có bản build sẵn (bottle), mọi gói build từ mã nguồn nên rất chậm.
- OrbStack: giới hạn RAM 8GB. Container chạy trong **một máy ảo Linux**, không chạy thẳng trên macOS (`docker info` báo ~7,8GiB, không phải 16GB).
- Shell là **bash**, không phải zsh → cấu hình nằm trong `~/.bash_profile`.

| Công cụ  | Phiên bản                      | Dùng để                                         |
| -------- | ------------------------------ | ----------------------------------------------- |
| kubectl  | v1.37.3 (kèm Kustomize v5.8.1) | Nói chuyện với cluster                          |
| kind     | v0.33.0                        | Tạo cluster trên máy, mỗi node là một container |
| helm     | v4.3.2                         | Cài ứng dụng dạng gói (Lab 2)                   |
| k9s      | 0.51.0                         | Giao diện Terminal để xem cluster               |
| skaffold | v2.25.0                        | Sửa code, tự build và deploy lại                |
| jq       | 1.8.2                          | Lọc JSON                                        |

### Thư mục và repo

```
~/Documents/Projects/Personal/devops/
  boutique-platform/     # repo của tôi: mọi cấu hình (kind, Helm, Kustomize, Terraform...)
    kind/kind-config.yaml
    NOTES.md
  microservices-demo/    # fork code của Google, gần như giữ nguyên
```

- Remote: `git@github.com:giangtran8396/...` (SSH).
- Email Git **cá nhân** đặt riêng cho từng repo (`git config user.email`, không dùng `--global`).
- Mô hình 2 repo: repo app (CI build image) tách khỏi repo platform (Argo CD đọc ở Lab 3).

### Tách môi trường học khỏi công việc

- Máy có **cluster công việc `orbstack`** trong OrbStack → **không bao giờ Quit OrbStack**.
- Cluster học dùng **kubeconfig riêng** `~/.kube/boutique`, không đụng `~/.kube/config`.
- **Mỗi Terminal mới phải `study-on`**. `KUBECONFIG` chỉ tồn tại trong shell đã `export` nó. Terminal không có `STUDY` thì kubectl/k9s đang nhìn cluster công việc, và **không báo lỗi**.
- Trong k9s: nhìn dòng `Context:` ở góc trên. An toàn hơn: `k9s --context kind-boutique`.
- Trước lệnh **thay đổi** (`apply`, `delete`, `edit`, `scale`, `patch`) luôn chạy `kubectl config current-context`.
  Lệnh **chỉ đọc** (`get`, `describe`, `logs`, `top`) chạy đâu cũng an toàn.

### study-on / study-off (trong `~/.bash_profile`)

> Chỉ cần gõ `study-on` / `study-off`. Phần dưới là giải thích.

```bash
alias study-on='cd ~/Documents/Projects/Personal/devops && export KUBECONFIG=~/.kube/boutique && export PS1="[STUDY kind-boutique] $PS1" && docker start $(docker ps -aq --filter "label=io.x-k8s.kind.cluster=boutique") && kubectl get nodes'
alias study-off='pkill -f "kubectl port-forward"; docker stop $(docker ps -q --filter "label=io.x-k8s.kind.cluster=boutique")'
```

- `study-on`: vào thư mục học → đặt KUBECONFIG → dấu nhắc có `[STUDY kind-boutique]` → bật 3 node → xem node.
- `study-off`: tắt port-forward (trả lại port 8080...) → dừng 3 node (dữ liệu giữ nguyên, khác `kind delete cluster`).
- Lọc theo **label** `boutique` để không bao giờ đụng container công việc.
- Sau khi bật lại, API server cần 30–60 giây "ấm máy", có thể báo `Forbidden`. Đợi rồi thử lại.

### Checklist sau study-off

```bash
pgrep -fl "kubectl port-forward"                                # trống
lsof -i :8080                                                   # trống
docker ps    --filter "label=io.x-k8s.kind.cluster=boutique"    # không còn container chạy
docker ps -a --filter "label=io.x-k8s.kind.cluster=boutique"    # 3 container Exited (vẫn còn)
# Terminal mới (không STUDY):
echo $KUBECONFIG                  # trống
kubectl config current-context    # orbstack
```

Đóng hết các cửa sổ Terminal học.

---

## 1. Cluster kind

```yaml
# boutique-platform/kind/kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```bash
kind create cluster --name boutique \
  --config boutique-platform/kind/kind-config.yaml \
  --kubeconfig ~/.kube/boutique
```

- Mỗi node = 1 container Docker (`kindest/node:v1.37.0`). Tên container = tên node.
- Pod = container chạy **bên trong** container node → `docker ps` chỉ thấy 3 node, không thấy pod.
- Chỉ control-plane có port: `127.0.0.1:<ngẫu nhiên>->6443` = API server. Xem bằng `grep server ~/.kube/boutique`.
- `apiVersion` + `kind` ở đầu mọi file YAML = "file mô tả loại gì, theo định dạng nào". Không phải tên container.
- `AGE` tính từ lúc đối tượng được tạo trong etcd. Dừng rồi bật lại vẫn tính tiếp.
- **Mỗi node kind "tưởng" có cả máy ảo** (8 nhân, ~8GB) → cluster tưởng có gấp 3 tài nguyên thật. Scheduler có thể xếp quá nhiều pod. Để ý giới hạn RAM OrbStack, nhất là từ Lab 5.

---

## 2. Kiến thức Kubernetes nền tảng

### Deployment → ReplicaSet → Pod → Container

```
Deployment  →  ReplicaSet  →  Pod  →  Container
(mong muốn,     (giữ đủ         (IP,      (chương trình
 phiên bản)      số lượng)       node)      thực sự chạy)
```

- Không tạo pod trực tiếp. Deployment tạo pod, pod chết thì tạo pod mới (tên mới, IP mới).
- IP pod thay đổi → service gọi nhau qua **Service** (tên cố định, ví dụ `productcatalogservice:3550`).
- Thường 1 pod = 1 container. Nhiều container khi phải sống chung: initContainer, sidecar (Istio, Lab 7).
- **N Deployment × `replicas: 1` = N pod.** Không ghi `replicas` thì mặc định 1.
- Tên pod: `frontend-54b9f9678-jtdzw` = Deployment + mã ReplicaSet + mã Pod.

### Rolling update

- Sửa `spec.template` (image, resources...) → **ReplicaSet mới** → pod mới (đổi cả mã ReplicaSet trong tên).
- ReplicaSet cũ giữ lại với `DESIRED 0` → để `kubectl rollout undo`.
- `kubectl rollout history deployment/X`: CHANGE-CAUSE là `<none>` nếu không ghi chú.
  Ghi chú bằng: `kubectl annotate deployment/X kubernetes.io/change-cause="..."`. Từ Lab 3, commit message trong Git đóng vai trò này.
- **Container restart** (tên pod giữ nguyên, RESTARTS tăng) ≠ **pod bị thay mới** (tên đổi, RESTARTS về 0).

### Luồng `kubectl apply`

```
kubectl → API server → etcd → controller → scheduler → kubelet
          (kiểm tra)   (lưu)  (tạo RS,Pod) (chọn node)  (tải image, chạy)
              ▲
      dry run dừng ở đây
```

- kubectl chỉ **ghi mong muốn**. Các thành phần khác tự thấy và làm theo → **vòng lặp điều hòa** (reconciliation loop). Argo CD (Lab 3) cũng hoạt động theo nguyên lý này.
- Trạng thái pod phản ánh từng bước: `Pending` (chờ scheduler) → `ContainerCreating` (kubelet tải image) → `Running`.

### Taint

- Control-plane: `node-role.kubernetes.io/control-plane:NoSchedule` (nhãn : hiệu lực). Worker: `<none>`.
- Pod chỉ được xếp lên node có taint nếu có **toleration** → **không pod ứng dụng nào nằm trên control-plane**.

### Khác

- **podCIDR:** mỗi node có dải IP pod riêng (`10.244.1.x` = worker2, `10.244.2.x` = worker).
- Scheduler xếp pod theo **requests** còn trống, không chia đều theo số lượng (worker 7 pod, worker2 5 pod).
- **initContainer** chạy trước container chính rồi thoát (ví dụ `busybox` trong loadgenerator, đợi frontend sẵn sàng).
- **port-forward** mở đường ống Mac → pod, vì IP pod chỉ tồn tại trong cluster.
- **Quyền (RBAC):**
  - `Forbidden` = nhận ra bạn nhưng không cho phép
  - `Unauthorized` = không nhận ra bạn
  - `connection refused` = không kết nối được
  - `kubectl auth whoami`: admin của kind thuộc group `kubeadm:cluster-admins`. Quyền thường cấp cho group.

---

## 3. Trước khi deploy: checklist

1. **Đúng cluster:** `kubectl config current-context`, `kubectl get nodes`
2. **Đúng file:** `ls -la <file>`, `git -C <repo> log -1 --oneline`
3. **File tạo gì:** `grep "^kind:" <file> | sort | uniq -c`, `grep "image:" <file>`
4. **Chạy thử:** `kubectl apply -f <file> --dry-run=server`
5. **So với hiện trạng:** `kubectl diff -f <file>`

- **Dry run** = làm mọi bước như thật nhưng dừng trước khi lưu vào etcd. Không tạo pod, không tải image, không tốn RAM.
- `--dry-run=server` đáng tin hơn `client` (API server kiểm tra gần như mọi lỗi).
- Cùng ý tưởng: `brew cleanup -n`, `helm --dry-run`, `terraform plan`.

---

## 4. Online Boutique

### Nội dung manifest (`release/kubernetes-manifests.yaml`, commit `c7cb6d5b`)

- **12 Deployment** = 11 service + `redis-cart` → **12 pod**.
- **12 Service:** loadgenerator không có; frontend có 2 (`frontend`, `frontend-external`).
- **11 ServiceAccount:** redis-cart dùng `default`.
- **13 image:** dòng thừa là `busybox` (initContainer của loadgenerator).
- Cách ghi tag:
  - `:v0.10.7` = ghim phiên bản
  - `@sha256:...` = ghim tuyệt đối
  - `redis:alpine` = **không ghim** (Lab 6 Kyverno sẽ chặn)

### Ai gọi ai

Tìm bằng bằng chứng:

```bash
for d in $(kubectl get deploy -o name); do
  echo "== $d"; kubectl set env $d --list | grep ADDR
done
```

```
Bạn (port-forward)  ─┐
loadgenerator       ─┴─▶ frontend
                           ├─▶ adservice
                           ├─▶ currencyservice
                           ├─▶ cartservice ──▶ redis-cart
                           ├─▶ productcatalogservice
                           ├─▶ shippingservice
                           ├─▶ recommendationservice ──▶ productcatalogservice
                           └─▶ checkoutservice
                                 ├─▶ cartservice
                                 ├─▶ productcatalogservice
                                 ├─▶ currencyservice
                                 ├─▶ shippingservice
                                 ├─▶ paymentservice
                                 └─▶ emailservice
```

- **checkoutservice = nhạc trưởng** (orchestrator) của đơn hàng.
- **productcatalogservice = điểm then chốt**, bị gọi từ 3 nơi. Chết là cả shop hỏng (Lab 8 chaos nhắm vào nó).
- **7 service lá** (không gọi ai): ad, currency, email, payment, productcatalog, shipping, redis-cart.
- loadgenerator có `FRONTEND_ADDR` hai lần: `--list` in biến của mọi container, kể cả initContainer.
- Kiểm chứng một đơn hàng bằng log: `kubectl logs deployment/emailservice --tail=5`.

### Cấu hình ≠ phụ thuộc thực tế

- frontend có `SHOPPING_ASSISTANT_SERVICE_ADDR` nhưng **không có** Deployment `shoppingassistantservice`. Đây là tính năng tùy chọn (trợ lý AI, cần AlloyDB + Google Cloud), chỉ bật khi thêm Kustomize component.
- Biến môi trường cho biết service **có thể** gọi ai. Log và tracing cho biết nó **thực sự** gọi ai. Lab 7: Kiali vẽ sơ đồ từ traffic thật, sẽ không có shoppingassistantservice.
- **Graceful degradation:** thiếu tính năng phụ thì hệ thống chính vẫn chạy. Ngược lại, productcatalogservice là phụ thuộc bắt buộc.

---

## 5. Readiness và Liveness

**Hình dung:** pod là một quầy hàng trong siêu thị.

- **Readiness:** "Quầy mở bán được chưa?" Chưa thì treo biển "Tạm nghỉ", khách sang quầy khác. Quầy vẫn còn đó.
- **Liveness:** "Nhân viên còn tỉnh không?" Ngất thì thay người.

|              | Readiness                                             | Liveness                              |
| ------------ | ----------------------------------------------------- | ------------------------------------- |
| Câu hỏi      | Sẵn sàng nhận request chưa?                           | Còn sống không?                       |
| Thất bại thì | Rút khỏi Service                                      | kubelet giết và chạy lại container    |
| Có restart?  | Không                                                 | Có                                    |
| Nhìn ở đâu   | `READY 0/1`                                           | `RESTARTS` tăng                       |
| Ví dụ thật   | adservice `0/1` sau khi bật lại (Java khởi động chậm) | cartservice bị liveness giết khi chậm |

**Rủi ro khi hai probe giống hệt nhau** (frontend, currencyservice):

```
Chậm → readiness fail → rút khỏi Service
     → liveness fail  → restart
     → vẫn chậm → restart tiếp → CrashLoopBackOff
```

"Chậm" biến thành "chết", vì restart không chữa được nguyên nhân.

**Nguyên tắc:**

- Liveness kiểm tra **thật nhẹ**: "tiến trình còn phản hồi không?"
- Readiness có thể kiểm tra kỹ hơn.
- Liveness **không bao giờ** kiểm tra service khác → tránh **cascading failure**.
- Service khởi động chậm nên có **startupProbe**, để liveness không giết nó lúc đang khởi động.
- Probe cũng là traffic: frontend gắn cookie giả (`x-readiness-probe`, `x-liveness-probe`) để không tạo phiên "khách ma".
- "Không thấy" ≠ "không có". Kiểm tra chính xác bằng:
  `kubectl get deploy X -o jsonpath='{.spec.template.spec.containers[0].livenessProbe}'; echo`

### Kiểu probe

| Kiểu        | Cách kiểm tra                | Dùng khi                   | Ví dụ                                            |
| ----------- | ---------------------------- | -------------------------- | ------------------------------------------------ |
| `httpGet`   | Gọi HTTP, mã 200–399 là đạt  | Service nói HTTP           | frontend → `/_healthz:8080`                      |
| `grpc`      | gRPC Health Check chuẩn      | Service nói gRPC           | currencyservice → `:7000`, cartservice → `:7070` |
| `tcpSocket` | Mở được kết nối tới cổng     | Không có HTTP/gRPC, như DB | Redis                                            |
| `exec`      | Chạy lệnh, thoát mã 0 là đạt | Kiểm tra tùy biến          | `redis-cli ping`                                 |

| Thông số              | Ý nghĩa                          | frontend | currencyservice | cartservice |
| --------------------- | -------------------------------- | -------- | --------------- | ----------- |
| `initialDelaySeconds` | Đợi bao lâu rồi mới kiểm tra     | 10       | 0 (mặc định)    | 15          |
| `periodSeconds`       | Kiểm tra mỗi bao lâu             | 10       | 10              | 10          |
| `timeoutSeconds`      | Quá bao lâu là thất bại          | 1        | 1               | 1           |
| `failureThreshold`    | Thất bại liên tiếp bao nhiêu lần | 3        | 3               | 3           |

Fail 3 lần × 10s ≈ **30 giây** mới phản ứng. Cấu hình probe được chỉnh **theo từng service**.

---

## 6. requests và limits

**Hình dung:** quán cà phê. requests = ghế đặt trước (chắc chắn có). limits = số ghế tối đa được ngồi.

```yaml
# frontend
requests: cpu: 100m, memory: 64Mi     # giữ chỗ
limits:   cpu: 200m, memory: 128Mi    # trần
```

- `100m` = 0,1 nhân CPU (1000m = 1 nhân). `64Mi` ≈ 67MB.
- **requests:** Scheduler dùng để chọn node. HPA tính % trên requests (`--cpu-percent=50` → 50m).
- **limits:**

|              | CPU                         | RAM                                         |
| ------------ | --------------------------- | ------------------------------------------- |
| Vượt limit   | Bị **bóp chậm** (throttle)  | Bị **giết ngay**                            |
| Kết quả      | Vẫn chạy, chậm đi           | `OOMKilled`, exit code **137**              |
| Vì sao       | CPU chia lượt được          | RAM không lấy lại được                      |
| Hậu quả tiếp | Probe có thể fail → restart | kubelet chạy lại → lặp thì CrashLoopBackOff |

**Nhớ nhanh: CPU thiếu thì chậm, RAM thiếu thì chết.**

- CrashLoopBackOff: kubelet đợi lâu dần giữa các lần chạy lại (10s, 20s, 40s... tối đa 5 phút).

---

## 7. securityContext: hai tầng

**Tầng pod** (mọi container trong pod):

| Thiết lập                              | Ý nghĩa                            |
| -------------------------------------- | ---------------------------------- |
| `runAsNonRoot: true`                   | Cấm chạy bằng root                 |
| `runAsUser: 1000` / `runAsGroup: 1000` | Chạy bằng user/group thường        |
| `fsGroup: 1000`                        | File trong volume thuộc group 1000 |

**Tầng container:**

| Thiết lập                         | Ý nghĩa                                     |
| --------------------------------- | ------------------------------------------- |
| `privileged: false`               | Không truy cập trực tiếp máy chủ            |
| `allowPrivilegeEscalation: false` | Không tự nâng lên root                      |
| `capabilities.drop: [ALL]`        | Bỏ hết quyền đặc biệt của Linux             |
| `readOnlyRootFilesystem: true`    | Không ghi được file, không cài thêm được gì |

**Nguyên tắc quyền tối thiểu.** Kẻ tấn công chiếm được frontend cũng gần như không làm được gì. Lab 6: Kyverno bắt buộc.

---

## 8. metrics-server và `kubectl top`

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deploy metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

- Chưa cài → `kubectl top` báo `Metrics API not available`. Kubernetes lõi chỉ định nghĩa API, việc thực hiện do thành phần cài thêm (giống CNI, CSI, Gateway).
- `--kubelet-insecure-tls`: kind dùng chứng chỉ tự ký. **Chỉ dùng khi học.**
- Số liệu lúc rảnh:
  - frontend: 4m CPU (4% của requests) → HPA 50% chưa scale, cần tăng tải nhiều.
  - adservice: 246Mi / limit 300Mi (**82%**, sát OOM).
  - cartservice (sau khi sửa): ~134Mi, CPU 11m.
- Pod thiếu trong `kubectl top pods` = đáng ngờ (container chết liên tục, không kịp đo).

---

## 9. Postmortem: cartservice CrashLoopBackOff (09/12/2026)

**Hiện tượng:** cartservice `0/1 CrashLoopBackOff`, 16 lần restart.

**Phát hiện:** `kubectl top pods` thiếu cartservice; node `boutique-worker2` (nơi có cartservice) dùng 337m CPU, gấp ~6 lần worker còn lại.

**Nguyên nhân gốc:** `limits.memory: 128Mi` quá thấp. cartservice (.NET) dùng ~133Mi khi chạy bình thường → **OOMKilled** (exit 137). Khi gần chạm trần, GC chạy liên tục → chậm → liveness timeout → cũng bị restart. Mỗi lần khởi động lại, .NET ngốn CPU → node CPU cao. Lỗi **đã có từ buổi trước** (Events 114m trước), không do khởi động lại.

**Bằng chứng:**

- `Last State: OOMKilled, Exit Code 137`, chỉ sống ~1,5 phút
- Log `--previous` bình thường tới lúc chết → OOM không báo trước trong log
- Events: `Liveness probe failed: timeout`, `Container server failed liveness probe, will be restarted`
- Sau khi sửa: dùng 133–134Mi (> 128Mi cũ), ổn định, `RESTARTS 0`

**Sửa:**

```bash
kubectl set resources deployment cartservice --limits=memory=256Mi --requests=memory=128Mi
```

→ ReplicaSet mới `7c787f6ff5`, pod mới `cartservice-7c787f6ff5-8p5tq`.

**Việc còn nợ:** đưa vào Git (Kustomize overlay, Lab 2). Nếu không, deploy lại sẽ quay về 128Mi và lỗi lại.

**Câu hỏi mở:** vì sao bản gốc 128Mi chạy được trên GKE? (.NET trên arm64/kind dùng nhiều RAM hơn?)

**Bài học:**

- Log không báo trước OOM. Phải nhìn `Last State`, `Exit Code`, Events.
- "Running" chưa chắc khỏe. Nhìn cả `READY` và `RESTARTS`.
- Bản sửa chỉ thành công khi chạy ổn định một thời gian. RAM tăng đều không dừng = rò rỉ bộ nhớ.

---

## 10. Lệnh gỡ lỗi pod

```bash
kubectl get pods -o wide                                  # READY, STATUS, RESTARTS, NODE, IP
kubectl get deploy,rs,pods                                # thấy cả 3 lớp
kubectl describe pod -l app=X | grep -A6 "Last State"     # lần chết gần nhất
kubectl describe pod -l app=X | tail -20                  # Events
kubectl logs deployment/X --previous --tail=30            # log trước khi chết
kubectl top pod -l app=X                                  # CPU/RAM thực tế
kubectl get deploy X -o jsonpath='{.spec.template.spec.containers[0].resources}'; echo
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
kubectl get events --sort-by=.lastTimestamp -w            # xem hậu trường
kubectl set env deployment/X --list                       # biến môi trường
```

| Exit code | Ý nghĩa                                                  |
| --------- | -------------------------------------------------------- |
| 137       | Bị giết cưỡng bức (SIGKILL), thường do OOM               |
| 255       | Bị tắt từ bên ngoài (ví dụ node dừng), `Reason: Unknown` |
| Khác 0    | Chương trình tự báo lỗi → đọc log                        |

**k9s:** `:pods` → chọn pod → `d` describe, `l` log, `y` YAML, `Esc` quay lại, `:q` thoát.
Cẩn thận: `Ctrl+D` xóa, `e` sửa. Luôn nhìn `Context:` trước.

---

## 11. Lỗi đã gặp

| Lỗi                                 | Nguyên nhân                                                      | Cách sửa                                                     |
| ----------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------ |
| Homebrew "Invalid input"            | Bộ gõ tiếng Việt                                                 | Chuyển sang bộ gõ tiếng Anh khi dùng Terminal                |
| Mọi gói build từ mã nguồn, rất lâu  | macOS 14 → Homebrew Tier 3                                       | Chấp nhận; cài vào lúc rảnh. Không tự nâng macOS máy công ty |
| `openssl` mặc định đổi sang bản 4   | Homebrew nâng gói phụ thuộc                                      | Quay lại: `brew unlink openssl@4 && brew link openssl@3`     |
| Alias mất ở Terminal mới            | Máy dùng bash, alias để trong `.zshrc`                           | Đặt vào `~/.bash_profile`                                    |
| `study-off: command not found`      | Cửa sổ mở trước khi đổi tên alias                                | Mở Terminal mới hoặc `source ~/.bash_profile`                |
| Alias bị lặp                        | Chạy `cat >>` hai lần (không idempotent)                         | Xóa bản thừa                                                 |
| `kubectl get nodes` ra `orbstack`   | Cửa sổ chưa đặt `KUBECONFIG`                                     | `study-on`                                                   |
| k9s "không có gì"                   | Terminal mới chưa `study-on` → nhìn cluster công việc            | `study-on` trước, kiểm tra `Context:`                        |
| Không tìm thấy `microservices-demo` | Hai thư mục `devops`; repo ở cấp 5, `find -maxdepth 4` không tới | Gộp về một chỗ, sửa `study-on`                               |
| `Forbidden` ngay sau `study-on`     | API server chưa nạp xong RBAC                                    | Đợi 30–60s                                                   |
| cartservice CrashLoopBackOff        | memory limit 128Mi quá thấp                                      | Xem postmortem mục 9                                         |

---

## 12. Nguyên tắc làm việc

- **Đoán trước, kiểm chứng sau** bằng cấu hình, log, số liệu.
- **Dừng ở lỗi đầu tiên.** Lỗi phía sau thường chỉ là hệ quả.
- **Hai nguồn mâu thuẫn** → kiểm tra có đang nhìn cùng một chỗ không (hai thư mục `devops`, hai cluster).
- **Xem trước rồi mới làm:** `-n`, `--dry-run`, `diff`, `plan`.
- **Nhìn trước khi xóa:** `ls -laR`, `diff`, rồi mới `rm -r` (xóa vĩnh viễn).
- **Idempotent:** chạy nhiều lần cùng kết quả (`kubectl apply`, `docker start`). `cat >>` thì không.
- **Cảnh báo luôn có lý do** (cảnh báo Command Line Tools → phát hiện Tier 3).
- Thư mục chỉ là repo Git khi `git status` chạy được. `pwd` = đang ở đâu, `ls` = ở đó có gì.
- Hệ thống vừa khởi động lại cần thời gian "ấm máy". Đừng vội kết luận là hỏng.
- Sửa tay trên cluster thì phải ghi lại và đưa vào Git sau.

---

## Tiến độ Lab 1

- [x] Bước 1: cluster 3 node
- [x] Bước 2: deploy, mở shop `localhost:8080`, đặt được đơn
- [x] Bước 3: ai gọi ai, probe, resources, securityContext
- [x] Bước 4: k9s (cơ bản)
- [~] Bước 5: metrics-server đã cài; còn HPA cho frontend
- [ ] Bước 6: tăng tải, xem HPA scale lên/xuống
- [ ] Phá rồi sửa: xóa pod frontend, xóa pod redis-cart, image sai tag, OOMKilled adservice
      (đã gặp OOMKilled thật với cartservice)

### Phá 1: Xóa pod frontend
- Lệnh: `kubectl delete pod -l app=frontend` (sau khi kiểm tra context!)
- Pod mới cùng ReplicaSet (`54b9f9678`), chỉ đổi đuôi, RESTARTS 0 = pod mới
- ReplicaSet tạo pod bù **ngay khi** pod cũ Terminating, không đợi chết hẳn
- Pod mới Running sau 1s, READY 1/1 sau 11s → tự hồi phục
- `kubectl delete` mặc định đợi pod biến mất (lần này 1s vì frontend thoát ngay khi nhận SIGTERM, trạng thái Error)
- `port-forward` gắn vào một pod cố định → pod chết thì "lost connection", KHÔNG tự nối lại
- Người dùng thật đi qua Service → tự chuyển sang pod READY khác
- Sự cố bên lề: chạy delete ở cửa sổ chưa study-on → lệnh rơi vào cluster công việc (không tìm thấy gì). Luôn kiểm tra context.

### Phá 2: Xóa pod redis-cart
- Volume: `emptyDir` → vòng đời gắn với **pod**, không gắn với container
  - Container restart → dữ liệu **còn** (redis-cart RESTARTS 2 mà giỏ vẫn còn)
  - Pod bị xóa → pod mới nhận thư mục trống → **mất** toàn bộ giỏ hàng
- Pod mới 1/1 sau 8s, cùng ReplicaSet
- Ảnh hưởng dây chuyền: redis-cart → cartservice → frontend (xem giỏ) + checkoutservice (đặt hàng)
- Log `--tail=20` không thấy lỗi vì sự cố đã bị log mới đẩy đi → tìm theo thời gian: `--since=15m`
- Dữ liệu quan trọng cần PersistentVolume / dịch vụ quản lý bên ngoài / backup (Lab 4, Lab 8)
- Log tìm theo thời gian (`--since=15m`), chú ý log ghi UTC: 08:10Z = 15:10 (UTC+7)
- Diễn biến ~7s: Connection reset (Redis chết giữa request) → ConnectTimeout 5000ms → tự kết nối lại
- cartservice KHÔNG restart, thư viện Redis tự reconnect (tự hồi phục ở tầng ứng dụng)
- Lỗi lan lên frontend: cả trang chủ và trang sản phẩm lỗi, vì mọi trang đều lấy số món trong giỏ
- So sánh: ads lỗi = warning, trang vẫn hiển thị (graceful degradation); cart lỗi = error, cả trang hỏng
- Nhiễu: `169.254.169.254` = metadata server của GCP, không có trên kind, bỏ qua


### Phá 3: Image sai tag + rollout undo
- `kubectl set image deployment/currencyservice server=...:v9.9.9` (set image bắt buộc chỉ định container)
- ReplicaSet mới VẪN được tạo: controller chỉ so YAML, không kiểm tra image tồn tại
- Scheduler báo Scheduled thành công; lỗi chỉ lộ ra ở kubelet (bước cuối)
- ErrImagePull (vừa thất bại) ↔ ImagePullBackOff (đang chờ), khoảng chờ tăng dần
- Đọc dòng `Failed` trong Events để biết nguyên nhân: not found / unauthorized / timeout / sai kiến trúc
- Rolling update: pod cũ giữ nguyên đến khi pod mới READY → service KHÔNG gián đoạn
- `rollout status` kẹt; sau progressDeadlineSeconds (600s) chỉ báo ProgressDeadlineExceeded, KHÔNG tự rollback
- `kubectl rollout undo` → dùng lại ReplicaSet cũ (6478b9fcf7), ReplicaSet lỗi về 0 → pod lỗi bị xóa
- Rollback tức thì, không tạo pod mới vì pod cũ chưa từng bị xóa
- Warning last-applied-configuration: lệnh set/undo làm cluster lệch khỏi file (drift).
  `kubectl apply` lại file sẽ ghi đè các sửa tay (cartservice 256Mi → 128Mi!). GitOps (Lab 3) giải quyết.

### Phá 4: OOMKilled adservice
- Hiện trạng: requests 180Mi, limits 300Mi, đang dùng 250Mi (83%)
- `kubectl set resources deployment adservice -c server --limits=memory=100Mi --requests=memory=64Mi`
- Chuỗi trạng thái: ContainerCreating → Running (13s) → OOMKilled (29s) → Running, RESTARTS 1
  → OOMKilled (45s) → CrashLoopBackOff
- Mỗi lần sống ~16s: Java chưa khởi động xong đã chạm trần 100Mi. READY luôn 0/1.
- Container chết trong pod (tên giữ nguyên, RESTARTS tăng, `OOMKilled`, exit 137)
  ≠ pod bị xóa (`Terminating`, pod mới tên mới)
- Pod cũ vẫn 1/1 → rolling