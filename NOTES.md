# NOTES: Lộ trình DevOps với Online Boutique
 
> Ghi chép theo nguyên tắc: đã làm gì, lỗi gì, sửa ra sao, vì sao.
> Cập nhật: 19/12/2026, Lab 2 (Phần A Helm xong; Phần B Kustomize: dev/prod chạy).
 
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
    helm/values-common.yaml   # dùng chung mọi môi trường (Lab 2)
    helm/values-dev.yaml
    helm/values-prod.yaml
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
- Chạy `study-on` hai lần trong cùng cửa sổ → dấu nhắc thành `[STUDY kind-boutique] [STUDY kind-boutique]`, vì alias **nối thêm** vào `PS1` (không idempotent). Vô hại; mở cửa sổ mới là hết. (Việc nhỏ cần sửa sau.)
 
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
- Vì vậy cột `MEMORY%` của `kubectl top nodes` **đánh giá thấp** mức dùng thật. Phải **cộng** RAM 3 node rồi chia cho ~7,8GB.
  Ví dụ 12/12 (dev 12 pod + prod 11 pod): 673 + 1089 + 1010 Mi ≈ 2,8GB → **~35%**, trong khi cột % chỉ báo 8–13%.
 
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
 
### `spec.template` và `pod-template-hash`
 
```yaml
kind: Deployment
metadata:            # của Deployment: name, namespace, labels (Helm gắn nhãn ở đây)
spec:
  replicas: 1
  template:          # KHUÔN POD → băm ra pod-template-hash
    metadata: { labels: { app: cartservice } }
    spec:
      containers: [ image, resources, probes, env... ]
```
 
- Deployment controller **băm nội dung `spec.template`** → tên ReplicaSet (`cartservice-7c787f6ff5`).
- Thứ **ngoài** template (namespace, nhãn Deployment, `replicas`, công cụ nào gửi YAML) **không tính**.
- Cùng khuôn → cùng hash, dù khác namespace hay khác công cụ. Ví dụ thật 12/12: cartservice cài bằng Helm ở `boutique-dev` có ReplicaSet `7c787f6ff5`, **trùng** với bản sửa tay 256Mi ở Lab 1 → bằng chứng values tái tạo đúng cấu hình.
- Upgrade/rollback mà khuôn không đổi → **pod không bị tạo lại**.
- API server **tự điền mặc định** trước khi lưu (`successThreshold: 1`, `protocol: TCP`, `imagePullPolicy`...) → `get -o yaml` luôn dài hơn file viết. So sánh bằng `kubectl diff`, đừng so bằng mắt.
- `imagePullPolicy: IfNotPresent` = node có image rồi thì không tải lại → pod lên trong vài giây. Tag `:latest` mặc định `Always` (thêm lý do cấm `latest`).
 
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
- **Namespace = ranh giới tên.** Phần lớn tham chiếu mặc định **cùng namespace**: Service `selector`, tên ngắn `productcatalogservice:3550` (đầy đủ: `productcatalogservice.default.svc.cluster.local`), HPA `scaleTargetRef` (chỉ có `apiVersion`, `kind`, `name`, **không có `namespace`**, xem bằng `kubectl explain hpa.spec.scaleTargetRef`).
  → Nhờ vậy dev và prod chạy chung cluster mà không đụng tên. Nhưng **chưa phải ranh giới bảo mật** (pod vẫn gọi chéo được bằng tên đầy đủ) → NetworkPolicy, Lab 6.
- Không ghi `-n` → kubectl dùng namespace `default`. Lỗi trông như: `deployments.apps "emailservice" not found in namespace "default"`.
- `service/kubernetes` (`10.96.0.1:443`) ở `default`: **API server tự tạo**, pod dùng nó để nói chuyện với API server. Không xóa.
- **ServiceAccount = căn cước của pod.** Mỗi workload nên có SA riêng (quyền tối thiểu): RBAC (Lab 6) và Istio `AuthorizationPolicy` (Lab 7) dựa vào nó. Dùng chung `default` thì không phân biệt được ai là ai.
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
- Cùng ý tưởng: `brew cleanup -n`, `terraform plan`.
- ⚠️ **`helm upgrade --dry-run=server` KHÔNG giống `kubectl --dry-run=server`**: nó không gửi YAML cho API server kiểm tra, chỉ cho template đọc cluster (`lookup`). Không bắt được `memory: abc` (kiểm chứng 13/12). Kiểm tra thật với Helm: xem mục 13, "Values sai kiểu".
 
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
  Từ Lab 2 thêm `-n <namespace>`. Lọc đơn của mình theo **nội dung**, vì loadgenerator đặt đơn liên tục đẩy đơn của mình ra khỏi `--tail`:
  `kubectl logs deployment/emailservice -n boutique-dev | grep "someone@"` (form checkout mặc định dùng `someone@example.com`).
 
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
 
**Việc còn nợ:** ~~đưa vào Git~~ → **Đã trả 12/12/2026**: `boutique-platform/helm/values-common.yaml` (Helm). Kustomize overlay làm ở Lab 2 Phần B.
 
**Câu hỏi mở:** vì sao bản gốc 128Mi chạy được trên GKE? (.NET trên arm64/kind dùng nhiều RAM hơn?)
 
**Manh mối (12/12):** ngay trong cùng commit `c7cb6d5b`, repo Google có **hai bộ cấu hình lệch nhau**:
 
| Nguồn | requests | limits |
| --- | --- | --- |
| `kubernetes-manifests/cartservice.yaml` (và `release/`) | 64Mi | 128Mi |
| `helm-chart/values.yaml` (= chart 0.10.7 trên registry) | 128Mi | **256Mi** |
 
Giả thuyết: người bảo trì đã nâng chart nhưng quên sửa manifest. Chưa phải kết luận. Bài học chung: hai bộ cấu hình chép tay song song sớm muộn sẽ lệch → lý do tồn tại của Helm/Kustomize.
 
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
kubectl explain hpa.spec.scaleTargetRef                   # đối tượng có những trường nào (không cần đối tượng thật)
kubectl describe pod -l app=X | grep -i pull              # "already present on machine" = dùng image cache
```
 
- Từ Lab 2: hầu như lệnh nào cũng cần `-n boutique-dev` / `-n boutique-prod`. Gõ sai tên namespace thì chỉ báo `not found`, **không gợi ý** → dùng Tab (cần `kubectl completion bash` trong `~/.bash_profile`).
- **`not found` không có nghĩa là "bị xóa".** Kubernetes không lưu lịch sử; nó chỉ báo "ở chỗ tôi tìm thì không có" (bị xóa, chưa tạo, sai tên hay sai namespace đều giống nhau). Đọc kỹ thông báo xem nó đã tìm **ở đâu**.
- `grep -A<n>` chỉ lấy n dòng sau → dễ **cắt mất** thứ cần xem, hoặc lấy nhầm khối của đối tượng khác (một file có thể chứa nhiều đối tượng, ví dụ `cartservice.yaml` chứa cả `redis-cart`). Luôn nhìn ngữ cảnh xung quanh (`-B`).
 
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
| HPA `frontend` mồ côi sau khi gỡ Lab 1 | HPA tạo tay, không có trong file → `delete -f` không xóa      | `kubectl delete hpa frontend` (mục 13)                       |
| `... not found in namespace "default"` | Quên `-n`, app đã chuyển sang `boutique-dev`                  | Thêm `-n boutique-dev`                                       |
| `namespaces "boquite-dev" not found`   | Gõ sai tên namespace                                          | Dùng Tab để tự hoàn thành                                    |
| `--set frontend.replicas=2` không có tác dụng, không báo lỗi | Template của chart không đọc key đó | Kustomize (Phần B) hoặc `--post-renderer` (mục 13)         |
| loadgenerator biến mất ở dev sau `helm upgrade` | `values-dev.yaml` bị ghi nhầm nội dung prod; chỉ kiểm bằng `ls` | `helm rollback`, sửa file, kiểm bằng `helm template` (mục 13) |
 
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
- **`ls` chứng minh file tồn tại, không chứng minh nội dung đúng.** Kiểm nội dung bằng `cat`, chắc hơn nữa là kiểm **kết quả** (`helm template` rồi đếm).
- **Phép thử có kết quả trùng mặc định thì không chứng minh gì.** Muốn biết công tắc có tác dụng, bật nó sang giá trị **khác** mặc định.
- **Nhiều nguồn bằng chứng độc lập** cùng một kết luận mới chắc (ví dụ `replicas`: values.yaml + `--set` + template đều xác nhận).
- Cột trong `kubectl get` là **trạng thái đã ghi** (status lưu trong etcd), không phải số đo trực tiếp. Muốn biết sự thật: **Conditions** và **Events**.
- Thói quen an toàn chỉ có tác dụng khi làm **mọi lần**, nhất là lúc vội (12/12: hai lần quên `current-context` / xóa trước khi xem).
- Ghi **vì sao** cạnh cấu hình (comment trong values, commit message). Helm/cluster nhớ **cái gì**, Git nhớ **vì sao**.
 
---
 
## Tiến độ Lab 1
 
- [x] Bước 1: cluster 3 node
- [x] Bước 2: deploy, mở shop `localhost:8080`, đặt được đơn
- [x] Bước 3: ai gọi ai, probe, resources, securityContext
- [x] Bước 4: k9s (cơ bản)
- [x] Bước 5: metrics-server + HPA `frontend` (cpu 50%, min 1, max 5)
- [x] Bước 6: tăng tải, HPA scale lên rồi xuống (11/12). _(Bổ sung: USERS bao nhiêu, lên tối đa mấy replica, mất bao lâu để giảm.)_
- [x] Phá rồi sửa: xóa pod frontend, xóa pod redis-cart, image sai tag, OOMKilled adservice
      (đã gặp OOMKilled thật với cartservice)
 
**Lab 1 xong 11/12/2026.**
 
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
- Pod cũ vẫn 1/1 → rolling update giữ shop chạy, pod mới kẹt CrashLoopBackOff
- Đã trả về 180Mi/300Mi (kiểm tra 12/12 bằng jsonpath resources). _(Bổ sung: trả về bằng `rollout undo` hay `set resources`?)_
 
### Drift cuối Lab 1 (kiểm tra 12/12 trước khi gỡ)
 
| Thay đổi tay | Trạng thái |
| --- | --- |
| cartservice 128Mi/256Mi | Đã vào Git: `helm/values-common.yaml` |
| HPA `frontend` | Đã xóa (mồ côi). Đưa lại vào Git sau |
| loadgenerator `USERS` tăng ở Bước 6? | `TARGETS` 14% lúc rảnh (Lab 1 chỉ 4%) → nghi chưa trả về. Đã gỡ cùng Lab 1 |
| metrics-server + `--kubelet-insecure-tls` | Vẫn chạy ở `kube-system`, chưa có trong Git |
 
---
 
## 13. Lab 2 Phần A: Helm (12/12/2026)
 
### Helm và Kustomize: giải bài toán gì
 
Một app chạy nhiều môi trường (dev/prod), mỗi nơi khác một chút. Chép nhiều bộ YAML → sửa một chỗ phải sửa nhiều nơi → lệch nhau (đúng như repo Google: manifest 128Mi, chart 256Mi).
 
| | Helm | Kustomize |
| --- | --- | --- |
| Hình dung | Khuôn đúc + bảng thông số | Bản gốc + miếng vá |
| Cách làm | Template `{{ .Values.x }}` + values | YAML thuần (base) + overlays/components |
| Quản lý phiên bản | Release, history, rollback | Không; dựa vào Git |
| Mạnh nhất khi | Cài phần mềm bên thứ ba (Prometheus, Argo CD...) | Tùy biến app của mình theo môi trường |
 
Thực tế thường dùng **cả hai**: công cụ ngoài cài bằng Helm, app mình viết bằng Kustomize, Argo CD đọc tất cả từ Git.
 
### Gỡ bản Lab 1
 
```bash
kubectl config current-context        # phải ra kind-boutique
kubectl delete -f microservices-demo/release/kubernetes-manifests.yaml
```
 
- `delete -f` chỉ xóa **đúng các đối tượng có trong file** (35 dòng = 12 Deploy + 12 Svc + 11 SA). Không "dọn sạch app".
 
| Thay đổi tay | Khi `delete -f` | Rủi ro |
| --- | --- | --- |
| Đối tượng riêng (HPA) | **Còn lại**, thành mồ côi | Âm thầm nắm quyền Deployment cùng tên tạo sau này |
| Sửa bên trong đối tượng (256Mi) | **Mất** theo Deployment | Cài lại từ file gốc → lỗi cũ quay về |
| Cài từ file khác (metrics-server) | Còn lại | — |
 
**HPA mồ côi:**
- `kubectl get hpa` vẫn báo `15%`, `REPLICAS 1`: số liệu **cũ** từ lần thành công cuối. Controller dừng ở bước "tìm Deployment" nên không bao giờ tới bước ghi status mới.
- Sự thật nằm ở Conditions/Events: `AbleToScale False  FailedGetScale  deployments.apps "frontend" not found`.
- Event `FailedGetScale (x12 over 2m53s)` → HPA kiểm tra **mỗi ~15 giây**.
- Event `metrics API ... unable to handle the request` ngay sau `study-on` = metrics-server đang khởi động, nhiễu.
- HPA ở `default` **không** với tới frontend ở `boutique-dev` (`scaleTargetRef` không có namespace).
- Nhưng một Deployment `frontend` mới ở `default` sẽ bị HPA mồ côi **tự nắm quyền** theo luật cũ không ai nhớ → xóa: `kubectl delete hpa frontend`.
 
### Chart
 
```bash
helm show chart  oci://us-docker.pkg.dev/online-boutique-ci/charts/onlineboutique
helm show values oci://...onlineboutique --version 0.10.7 > /tmp/ob-values-0.10.7.yaml   # 221 dòng
```
 
- `version: 0.10.7` = phiên bản **chart** (SemVer, không có `v`). `appVersion: v0.10.7` = phiên bản **app** bên trong. Ở đây trùng nhau; ngoài đời thường khác (kube-prometheus-stack `7x.y.z` chứa Prometheus `v3.x`).
- `apiVersion: v2` = định dạng chart Helm 3+. `type: application` (cài được) / `library` (chỉ chứa hàm dùng chung).
- Không ghi `--version` → lấy bản mới nhất. **Luôn ghim `--version`.** Dòng `Digest: sha256:...` giống ghim image.
- Chart 0.10.7 **khác** manifest Lab 1: cartservice 128Mi/256Mi, redis-cart có **ServiceAccount riêng** (12 SA thay vì 11). `redis-cart` nằm chung trong `templates/cartservice.yaml`.
- Values **bật/tắt cả khối YAML** bằng `{{ if }}`: `opentelemetry-collector.yaml` mặc định tắt (bật ở Lab 5).
 
### Xem trước khi cài
 
```bash
CHART=oci://us-docker.pkg.dev/online-boutique-ci/charts/onlineboutique
helm template onlineboutique $CHART --version 0.10.7 -f <values> | grep "^kind:" | sort | uniq -c   # tạo gì
helm template ... | grep "^# Source:" | sort -u                                                     # template nào
helm template ... --show-only templates/cartservice.yaml | grep -B2 -A8 "resources:"               # một template
```
 
- `helm template` sinh YAML ra màn hình, **không đụng cluster**.
- **Đếm `kind:`**, không đếm `# Source:`. Template bị tắt bởi `if` vẫn in `# Source:` + comment bản quyền (nằm ngoài `if`).
 
### Values: trộn thế nào
 
- **Trộn sâu** (deep merge) với **map**: chỉ cần ghi key muốn đổi, phần còn lại giữ mặc định. Bỏ `create`, `name` là an toàn; ghi riêng `memory` thì `cpu` vẫn giữ `200m/300m`.
- ⚠️ **List** (`env`, `tolerations`, `args`) bị **thay nguyên**. Ghi một biến `env` là mất hết env mặc định.
- **Thứ tự ưu tiên:** mặc định chart → `-f a.yaml` → `-f b.yaml` → `--set`. **Cái áp dụng sau thắng.**
- ⚠️ **Gõ sai key hoặc key không được template đọc → Helm im lặng bỏ qua**, không báo lỗi. Kiểm bằng `helm template` với một giá trị **khác mặc định** (ví dụ tạm đổi 256Mi → 250Mi bằng `sed` ra file `/tmp`).
- **Template mới là sự thật**, `values.yaml` chỉ là danh sách gợi ý. Đánh giá chart lạ: `grep -n "\.Values" templates/*.yaml`.
 
### Giới hạn của Helm: `replicas`
 
- Chart 0.10.7 **không cho chỉnh `replicas`**. Ba nguồn xác nhận: `values.yaml` không có, `--set frontend.replicas=2` không đổi gì, `templates/frontend.yaml` không đọc `.Values.frontend.replicas` → Kubernetes mặc định 1.
- **Chỉ chỉnh được những gì tác giả chart khoét lỗ `{{ }}` sẵn.**
 
| Cách có prod 2 replica | Trong Git? | Giữ qua `helm upgrade`? | Nhược điểm |
| --- | --- | --- | --- |
| Sửa template (fork chart) | Có | Có | Tự bảo trì bản fork |
| `kubectl scale` | **Không** | Có thể | Drift gõ tay |
| HPA `minReplicas: 2` | Có | Có | Cài ngoài chart, chỉ hợp khi muốn autoscale |
| Kustomize vá (`--post-renderer`) | Có | Có | Thêm một công cụ |
 
→ Quyết định: replica cho prod làm ở **Phần B (Kustomize)**.
 
### Cấu trúc values: xếp lớp
 
```
helm/values-common.yaml   cartService: requests 128Mi / limits 256Mi (+ comment vì sao)
helm/values-dev.yaml      loadGenerator.create: true   # traffic giả để lỗi lộ ra sớm
helm/values-prod.yaml     loadGenerator.create: false  # không đơn hàng/email giả
```
 
- Ghi rõ cả giá trị **trùng mặc định** nếu mình **phụ thuộc** vào nó (chart sau có thể đổi mặc định) và để đánh dấu quyết định có chủ ý.
- Chỉ ghi những gì khác mặc định hoặc cần chốt. Luôn kèm comment **vì sao**.
- DRY: phần chung tách ra `values-common.yaml`, mỗi môi trường một file mỏng.
- loadgenerator: dev bật (synthetic traffic, có dữ liệu cho Lab 5/8; tắt nếu thiếu RAM), prod tắt. Tắt rồi còn 11 Deploy / **12 Service** / 11 SA (loadgenerator không có Service).
 
### Cài
 
```bash
helm upgrade onlineboutique $CHART --install --create-namespace -n boutique-<env> \
  --version 0.10.7 -f boutique-platform/helm/values-common.yaml -f boutique-platform/helm/values-<env>.yaml
```
 
- `upgrade --install` = chưa có thì cài, có rồi thì nâng cấp → **idempotent**.
- `STATUS: deployed` = API server đã nhận và lưu YAML, **không** có nghĩa pod đã Ready (giây thứ 8: lẫn lộn `ContainerCreating`, `Running 0/1`, `Init:0/1`). Muốn chờ: `--wait --timeout`. CI/CD gần như luôn dùng.
- NOTES của chart nhắc chờ LoadBalancer IP: trên kind `frontend-external` kẹt `<pending>` mãi → dùng port-forward.
- Pod lên nhanh vì image đã có trên node từ Lab 1 (`IfNotPresent`). Giỏ hàng trống: `emptyDir` mới + namespace mới.
- Kiểm tra như người dùng: port-forward → đặt đơn → `kubectl logs deployment/emailservice -n boutique-dev | grep someone@`.
 
### Release: Helm nhớ ở đâu
 
```bash
helm list -A                                     # chỉ thấy release do Helm cài
kubectl get secrets -n boutique-dev              # sh.helm.release.v1.onlineboutique.v1
helm get values onlineboutique -n boutique-dev   # chỉ USER-SUPPLIED VALUES
helm get values onlineboutique -n boutique-dev --all
helm history onlineboutique -n boutique-dev
```
 
- `helm list` chỉ đọc **sổ của Helm**, không quét cluster (metrics-server, CoreDNS... không hiện). Một release = **cả gói** = 1 dòng.
- Release lưu trong **Secret** `sh.helm.release.v1.<tên>.v<revision>`, **nằm trong namespace của release**. Mac không giữ gì → đồng nghiệp có kubeconfig thấy y hệt. (So sánh: Terraform mặc định lưu state trong file, Lab 4.)
- Hai release **cùng tên** ở hai namespace không đụng nhau.
- Secret chứa cả values → có mật khẩu thì ai đọc được Secret đều thấy (Lab 6).
- `helm get values`: comment **mất**, thứ tự key bị sắp lại → Helm lưu **dữ liệu**, không lưu văn bản. **Helm nhớ cái gì, Git nhớ vì sao.**
 
### History và rollback
 
- **Mỗi `upgrade` là một revision mới**, kể cả khi nội dung không đổi. Revision cũ → `superseded`.
- `helm rollback <release> <rev>` **không quay ngược số**: tạo revision mới `Rollback to 1`. Lịch sử chỉ ghi thêm (giống `git revert`, không phải `git reset`).
- **Helm ghi sổ, Kubernetes so khuôn:** revision mới mà khuôn pod không đổi → pod **không** bị tạo lại (AGE giữ nguyên, cùng hash).
- **Rollback dập lửa, sửa file mới chữa bệnh.** Chỉ rollback mà file sai → lần upgrade sau lỗi quay lại.
 
### Sự cố nhỏ: loadgenerator biến mất ở dev (12/12, 15:38)
 
- **Hiện tượng:** sau `helm upgrade` dev (revision 2) chỉ còn 11 pod, thiếu loadgenerator.
- **Phát hiện:** đếm lại số pod (12 → 11).
- **Nguyên nhân:** `values-dev.yaml` chứa nhầm nội dung prod (`create: false`). Lúc tạo file chỉ kiểm bằng `ls`.
- **Bằng chứng:** `cat values-dev.yaml` và `helm get values` đều ra `create: false`. Helm làm đúng theo đầu vào.
- **Xử lý:** `helm rollback onlineboutique 1` (revision 3, loadgenerator sống lại, cùng hash `9878487f4`) → sửa file → `helm template ... | grep "^kind: Deployment" | wc -l` ra 12 → upgrade (revision 4, pod không bị tạo lại) → commit.
- **Bài học:** kiểm **kết quả**, không chỉ kiểm file có tồn tại.
 
### Sửa tay rồi `helm upgrade` (13/12, chặng 3)
 
Thí nghiệm trên `frontend` ở `boutique-dev`:
 
| Sửa tay | Chart có khai báo trường đó? | `helm upgrade` | Kết quả |
| --- | --- | --- | --- |
| `kubectl edit`: `replicas` 1 → 2 | **Không** | Thành công (rev 5) | Vẫn 2. Helm không thấy, không báo, không sửa |
| `kubectl set resources`: memory 128Mi → 200Mi | **Có** | **FAILED** (rev 6) | `conflict with "kubectl-set" ... limits.memory`. Vẫn 200Mi |
| (như trên) | Có | `--force-conflicts` (rev 7) | Về 128Mi, dùng lại ReplicaSet `64cbfd999b` |
 
- **Helm 4 dùng Server-Side Apply (SSA):** API server nhớ **chủ sở hữu từng trường** (`helm`, `kubectl-set`, `kubectl-edit`...). Helm muốn đổi trường mà người khác vừa đổi sang giá trị khác → **conflict**, từ chối thay vì đè im lặng. (Helm 3 thường đè im lặng.)
- Không khai báo trường thì không tranh quyền → không conflict → drift **tồn tại vĩnh viễn** qua mọi lần upgrade.
- Upgrade thất bại vẫn tạo revision (`failed`, kèm nguyên văn lỗi); revision trước vẫn là `deployed`.
- `--force-conflicts`: giành lại **chỉ những trường Helm khai báo mà bị tranh**. Không đụng `replicas`.
- `--force-replace`: **xóa rồi tạo lại** đối tượng → nguy hiểm, gián đoạn.
- Gặp conflict, hỏi trước: **thay đổi tay có chủ ý không?** Có → đưa vào values (Git) rồi upgrade (giá trị trùng thì hết conflict). Không → Git thắng, `--force-conflicts`.
- Drift ở trường Helm không quản lý phải tự dọn: `kubectl scale deployment frontend -n boutique-dev --replicas=1`.
- **Kết luận:** `helm upgrade` **không** đưa cluster về đúng Git. Nó chỉ quản lý những trường chart khai báo. Lab 3: Argo CD `selfHeal` so sánh liên tục và tự sửa lệch.
 
### Phá: values sai kiểu (13/12)
 
`--set cartService.resources.limits.memory=abc`
 
- **Helm không bắt lỗi**: với nó `abc` chỉ là chuỗi. Chart không có `values.schema.json` nên không kiểm kiểu.
- **API server bắt**: `quantities must match the regular expression '^([+-]?[0-9.]+)([eEinumkKMGTP]*[-+]?[0-9]*)$'`.
- Revision 8 `failed`, revision 7 vẫn `deployed`, cartservice không đổi (cùng pod). Không cần rollback.
- ⚠️ Release nhiều đối tượng được gửi **từng cái một** → thất bại giữa chừng có thể để lại trạng thái **nửa cũ nửa mới**. CI/CD: `--rollback-on-failure` (Helm 3 gọi là `--atomic`; tự bật `--wait`).
- `--server-side` mặc định `auto` → Helm 4 dùng Server-Side Apply.
 
**Bắt lỗi trước khi cài:**
 
| Cách | Bắt được `abc`? | Tạo revision? |
| --- | --- | --- |
| `helm template` | Không (chỉ ghép chữ) | Không |
| `helm upgrade --dry-run=server` | **Không** | Không |
| `helm template -n <ns> ... \| kubectl apply --dry-run=server -n <ns> -f -` | **Có** | Không |
| `helm upgrade` thật | Có, nhưng đã muộn | Có (`failed`) |
 
- `helm template` **cũng cần `-n`**: template ghi `namespace: {{ .Release.Namespace }}` vào YAML. Thiếu `-n` → YAML ghi `default` → kubectl từ chối: `the namespace from the provided object "default" does not match the namespace "boutique-dev"`. Lỗi namespace **che mất** lỗi thật.
- Warning `missing the kubectl.kubernetes.io/last-applied-configuration annotation`: đối tượng do Helm (SSA) tạo, không phải `kubectl apply`. Chỉ dùng `kubectl apply` để **dry-run**; apply thật lên đối tượng Helm quản lý sẽ thêm chủ sở hữu thứ hai → conflict về sau.
- Đừng lọc output bằng `grep` quá sớm: mất bằng chứng (lần đầu lọc ra trống, thật ra là lỗi namespace).
 
**Rolling update không cộng dồn mà chuyển dần:** tổng pod cuối = `replicas`. Giữa chừng có thể thấy thêm 1 pod (vượt trội) để không gián đoạn (2 cũ + 1 mới → 1 cũ + 2 mới → 0 + 2).
 
**`DESIRED` vs `CURRENT`:** `scale --replicas=1` đổi `DESIRED` ngay (mong muốn), `CURRENT` giảm sau khi pod thừa bị dừng (hiện trạng). Khoảng chênh = vòng lặp điều hòa đang làm việc.
 
### Tự viết chart: `mini-boutique` (13/12, chặng 4)
 
`boutique-platform/helm/charts/mini-boutique`, cài vào `boutique-mini`: frontend + productcatalogservice riêng, **mượn** các service còn lại của `boutique-dev`.
 
**`helm create` sinh ra:**
 
| File | Vai trò |
| --- | --- |
| `Chart.yaml` | `name`, `version` (chart), `appVersion` (app). Chart chỉ thật sự cần file này |
| `values.yaml` | Thông số mặc định |
| `templates/` | Khuôn YAML có `{{ }}` |
| `templates/NOTES.txt` | Lời nhắn in ra sau khi cài |
| `templates/_helpers.tpl` | Hàm dùng chung; `_` đầu tên = không render thành YAML |
| `templates/tests/` | Pod kiểm tra cho `helm test` |
| `.helmignore` | File không đóng gói vào chart |
 
Chart mẫu có nút `replicas` đúng cách:
 
```yaml
{{- if not .Values.autoscaling.enabled }}
replicas: {{ .Values.replicaCount }}
{{- end }}
```
 
→ Bật HPA thì **nhường** `replicas` cho HPA (tránh hai bên tranh một trường, như conflict ở chặng 3). `{{-` = xóa khoảng trắng/xuống dòng phía trước.
 
**Cú pháp template đã dùng:**
 
| Cú pháp | Ý nghĩa |
| --- | --- |
| `{{ .Values.frontend.replicas }}` | Điền một giá trị |
| `{{ .Values.image.registry }}/frontend:{{ .Values.image.tag }}` | Ghép chuỗi |
| `{{- toYaml .Values.frontend.resources \| nindent 12 }}` | Cả khối map → YAML, xuống dòng + thụt 12. `\|` = đưa kết quả sang hàm sau. Sai số thụt → YAML lỗi hoặc **hợp lệ nhưng sai nghĩa** |
| `{{- range $name, $u := .Values.upstreams }} ... {{- end }}` | Lặp qua map. `$name` = key, `$u` = giá trị |
| `$.Values.x` (trong `range`) | Trong `range`, `.` đổi nghĩa thành "mục hiện tại"; `$` = gốc |
| `---` | Ngăn nhiều đối tượng trong một file template |
 
- `toYaml` và `range` trên map **sắp key theo bảng chữ cái** → output ổn định mỗi lần render → `pod-template-hash` không đổi vô cớ (nếu thứ tự ngẫu nhiên, mỗi lần upgrade sẽ rolling update dù không sửa gì).
- Helm render **Service trước Deployment** (sắp theo loại đối tượng), dù trong file viết ngược lại.
- **Một con số chỉ nằm ở một chỗ.** Ban đầu frontend ghi cứng `productcatalogservice:3550` → đổi `productcatalog.port` là shop hỏng (hai nguồn sự thật). Sửa: `productcatalogservice:{{ .Values.productcatalog.port }}`. Kiểm bằng `--set productcatalog.port=4000` (chỉ cho lần render đó, không sửa file, không đụng cluster).
- `grep` phân biệt hoa thường: `port: 4000` không bắt `containerPort: 4000` → `-i`.
 
**Gọi chéo namespace bằng DNS:** `cartservice.boutique-dev.svc.cluster.local:7070` (gọn: `cartservice.boutique-dev:7070`). Tên ngắn = cùng namespace với pod gọi.
 
**Lấy cấu hình từ cluster, không từ file:** `kubectl set env deployment/X -n <ns> --list`. Template chart có `COLLECTOR_SERVICE_ADDR` nhưng bị `{{ if }}` tắt → **không có** trong pod. productcatalogservice thật chỉ có `PORT=3550`, `DISABLE_PROFILER=1`, `EXTRA_LATENCY=` (công tắc giả lập chậm, dùng Lab 5/8).
 
**Cài và kiểm tra:**
 
```bash
kubectl create namespace boutique-mini --dry-run=client -o yaml | kubectl apply -f -   # idempotent
helm template mini <chart> -n boutique-mini | kubectl apply --dry-run=server -n boutique-mini -f -
helm upgrade mini boutique-platform/helm/charts/mini-boutique --install -n boutique-mini
kubectl -n boutique-mini port-forward svc/frontend 8081:80                            # port-forward vào Service
```
 
- Không có readiness probe → `1/1` ngay khi tiến trình chạy, **không** có nghĩa app sẵn sàng. Chart tự viết còn thiếu: probe, `securityContext`, ServiceAccount riêng.
- Shop mini và shop dev **chung giỏ hàng**: cùng cartservice dev + cookie `shop_session-id` gắn với `localhost`, **không phân biệt cổng**. Môi trường thử dùng chung dữ liệu môi trường khác = nguy hiểm (với prod càng nghiêm trọng) → NetworkPolicy (Lab 6) hoặc tách cluster.
 
**`Chart.yaml`:**
- `helm create` đặt sẵn `appVersion: "1.16.0"` (của nginx) → `helm list` báo sai. Sửa thành `v0.10.7`.
- `helm list` đọc Secret trong cluster → sửa `Chart.yaml` phải `helm upgrade` mới thấy.
- **Chart thay đổi thì tăng `version`** (0.1.0 → 0.1.1). Cùng số phiên bản mà nội dung khác = không biết đang dùng bản nào.
- Đổi `version`/`appVersion` không đụng khuôn pod → upgrade không tạo lại pod.
- `{{ .Values.image.tag | default .Chart.AppVersion }}` (chart chính thức hay dùng): có `image.tag` thì dùng, không thì lấy `appVersion` → con số phiên bản app chỉ ở một chỗ.
 
**Dọn sau bài phá:** `helm list` hiện **revision mới nhất**, kể cả `failed` → dev hiện `failed` (rev 8) dù đang chạy rev 7. Upgrade đúng một lần (rev 9) để sổ sạch.
 
### Git
 
- `git status` gộp thư mục mới thành một dòng (`helm/`); xem từng file: `git status -u`.
- Git **không lưu đổi tên**, chỉ lưu nội dung và tự suy ra lúc xem lịch sử. `git mv` = `mv` + `git add`.
- `git add <file cụ thể>`, không `add .`. Commit message: dòng tóm tắt + vì sao + cách dùng (`-f values-common.yaml -f values-<env>.yaml`).
 
### Trạng thái cluster (12/12 cuối buổi)
 
| Namespace | Release | Revision | Pod |
| --- | --- | --- | --- |
| `boutique-dev` | onlineboutique (chart 0.10.7) | 9 (13/12) | 12 (có loadgenerator) |
| `boutique-prod` | onlineboutique (chart 0.10.7) | 1 | 11 |
| `boutique-mini` | mini (chart tự viết mini-boutique 0.1.1) | 2 | 2 (frontend, productcatalogservice) |
 
> **Từ 19/12:** đã `helm uninstall` cả 3 release, xóa namespace `boutique-mini`. Dev/prod giờ do **Kustomize** quản lý (mục 14). Values và chart vẫn nằm trong Git, cài lại được bất cứ lúc nào.
| `default` | — | — | trống (chỉ `service/kubernetes`) |
| `kube-system` | — | — | metrics-server |
 
---
 
## 14. Lab 2 Phần B: Kustomize (16–19/12/2026)
 
### Kustomize làm gì
 
Lấy YAML **có sẵn, chạy được**, rồi **vá** cho từng môi trường. Không `{{ }}`, không values. Có sẵn trong kubectl (`kubectl kustomize <dir>` để xem, `kubectl apply -k <dir>` để cài).
 
| Khái niệm | Là gì | Ở repo của tôi |
| --- | --- | --- |
| **base** | YAML gốc, phần chung mọi môi trường | `kustomize/base` (Google base + vá cartservice) |
| **overlay** | Base + vá cho **một** môi trường | `kustomize/overlays/dev`, `overlays/prod` |
| **component** | Miếng vá dùng lại được, bật/tắt | `without-loadgenerator`, `non-public-frontend` (prod) |
| **patch** | Deployment thu nhỏ: `kind` + `name` để tìm, cộng đúng trường muốn đổi | cartservice 256Mi, frontend `replicas: 2` |
 
- **Rollback = Git** (`git revert` rồi apply lại đúng overlay). Không có release/history như Helm. Apply **base** lên prod **không phải** rollback: mất hết đặc trưng của prod.
- Vá được **mọi trường**, kể cả trường **chưa tồn tại** (base Google không có `replicas`, patch vẫn thêm được) → làm được việc chart Helm 0.10.7 chịu thua.
- **Strategic merge hiểu cấu trúc Kubernetes:** list `containers` được khớp theo `name` → `- name: server` vá vào đúng container, giữ `image`, CPU... (Khác Helm values: list bị thay nguyên.)
- `$patch: delete` = chỉ thị **xóa cả đối tượng** (component `without-loadgenerator`).
- `namespace:` trong overlay → Kustomize **ghi namespace vào mọi đối tượng** (35/35). Namespace nằm **trong Git**, không phụ thuộc người gõ nhớ `-n` (Helm: `-n` → `.Release.Namespace`, chỉ nằm trong lệnh). `kubectl apply -k` không cần `-n`.
 
### Base của Google
 
- `microservices-demo/kustomize/base/` **không** giống hệt `kubernetes-manifests/`: `diff -rq` báo mọi file khác. `diff` từng file: chỉ khác **dòng image**.
  - `kubernetes-manifests/`: `image: cartservice` (tên trần, chỗ trống để **skaffold** điền image tự build)
  - `kustomize/base/`: image đầy đủ `...:v0.10.7`
- → cartservice trong base Google vẫn **128Mi** (suy ra từ "chỉ khác dòng image"). Nợ drift quay lại ở phía Kustomize.
- Base Google = **12 Deploy / 12 Svc / 11 SA** (giống manifest Lab 1; chart Helm có 12 SA).
- Trỏ base bằng **URL Git ghim phiên bản** (`...//kustomize/base?ref=v0.10.7`), không bằng đường dẫn trên máy: Argo CD (Lab 3) chỉ thấy GitHub. `//` tách repo với thư mục bên trong. `?ref=` ≈ `--version` của Helm.
 
### Cấu trúc
 
```
boutique-platform/kustomize/
  base/kustomization.yaml          # Google base ?ref=v0.10.7 + patch cartservice 128Mi/256Mi (≈ helm/values-common.yaml)
  overlays/dev/kustomization.yaml  # namespace boutique-dev; giữ loadgenerator
  overlays/prod/kustomization.yaml # namespace boutique-prod; without-loadgenerator, non-public-frontend, frontend replicas 2
```
 
- Vá cartservice ở **base**: thứ môi trường nào cũng cần thì đặt ở chỗ chung, để môi trường mới (stage...) **không thể quên** mà bị OOMKilled.
- Dev giữ loadgenerator (khác gợi ý của tài liệu, nhất quán với quyết định bên Helm); 2 component dùng ở prod.
- Lưu ý: 256Mi giờ nằm ở **hai chỗ** (`helm/values-common.yaml` và `kustomize/base`). Chấp nhận vì Lab 2 cố tình làm cả hai cách; ngoài đời mỗi app chọn **một** công cụ.
 
### Chuyển dev/prod từ Helm sang Kustomize
 
- Chọn **thay** Helm bằng Kustomize trong cùng namespace (không chạy song song): RAM 8GB có hạn, và một môi trường chỉ nên do **một** công cụ quản lý (hai công cụ ghi cùng đối tượng → conflict như chặng 3).
- `helm uninstall` xóa release và Secret lịch sử (cài lại bắt đầu revision 1; giữ lịch sử: `--keep-history`). **Namespace vẫn còn**: tạo bởi `--create-namespace`, nằm ngoài release. Công cụ chỉ xóa thứ nó tạo ra → namespace rỗng là rác phổ biến.
- `kubectl delete namespace` thì ngược lại: xóa **mọi thứ bên trong**.
 
### Kiểm tra
 
```bash
kubectl kustomize <dir> | grep "^kind:" | sort | uniq -c                 # tạo gì
kubectl kustomize <dir> | kubectl create --dry-run=client -o json -f - \
  | jq 'select(.kind=="Deployment" and .metadata.name=="cartservice") | .spec.template.spec.containers[0] | {name, image, resources}'
kubectl apply -k <dir> --dry-run=server | grep -v "created (server dry run)"   # chỉ in dòng bất thường
kubectl apply -k <dir>
```
 
- `kubectl create -o json` với nhiều đối tượng in **từng JSON riêng** (không gom thành `List`) → `jq` lọc trực tiếp, không dùng `.items[]`. (Lỗi `Cannot iterate over null` × 35 = jq đã nhận đủ 35 đối tượng.)
- Dán lệnh nhiều dòng thành một dòng: `\` theo sau là **dấu cách** (không phải xuống dòng) → thành một tham số `" "` → `specify one path`, `Unexpected args: [ ]`. Dán một dòng, bỏ `\`.
 
### Kết quả
 
| | dev | prod |
| --- | --- | --- |
| Deployment / Service / SA | 12 / 12 / 11 | 11 / 11 / **11** |
| Pod | 12 | **12** (frontend × 2) |
| frontend Service | `frontend` + `frontend-external` | chỉ `frontend` (ClusterIP, EXTERNAL-IP `<none>`) |
 
- Component `without-loadgenerator` xóa Deployment nhưng **quên ServiceAccount** `loadgenerator` → SA mồ côi ở prod. Luôn đếm `kind:` sau khi ghép. (Có thể tự thêm `$patch: delete` cho nó.)
- Prod không tự mở LoadBalancer: ngoài đời mọi lưu lượng vào qua cổng chung (Ingress/Gateway, Lab 7).
- RAM: 666 + 1091 + 1005 Mi ≈ 2,8GB ≈ **35%** (ngang bản Helm).
 
**Hash ReplicaSet so sánh** (cùng khuôn = cùng hash, bất kể công cụ hay namespace):
 
| Service | Kustomize | Helm | Lab 1 |
| --- | --- | --- | --- |
| cartservice | `7c787f6ff5` | `7c787f6ff5` | `7c787f6ff5` (sau sửa 256Mi) |
| frontend | `54b9f9678` | `64cbfd999b` | `54b9f9678` |
| currencyservice | `6478b9fcf7` | `56cdd6d6c6` | `6478b9fcf7` |
| productcatalogservice | `99c4c7c7f` | `59ccf94445` | |
| paymentservice | `78478447c` | `86b76b6f56` | |
| redis-cart | `6fdc7894b7` | `5fbcd4f94f` | |
 
→ Kustomize base **chính là** manifest Lab 1 (hash trùng NOTES). Chart Helm khác manifest ở **5** service, không chỉ cartservice. _(Để dành: so `kubectl get deploy -o yaml` xem 4 service kia khác ở đâu.)_
 
**Bằng chứng miếng vá cartservice có tác dụng (4 nguồn):** render 256Mi · cluster `jsonpath` 256Mi · hash `7c787f6ff5` · **thực tế dùng 126Mi → 142Mi sau ~7 phút** (> 128Mi cũ, RESTARTS 0). RAM .NET **tăng dần** theo request, không đứng yên → số đo lúc mới khởi động chưa đủ kết luận.
 
### Tổng kết: Helm hay Kustomize? (rút từ trải nghiệm Lab 2)
 
**Câu trả lời của tôi:**
1. **Kustomize dễ hơn:** overlay viết bằng chính YAML Kubernetes → dễ nhìn, dễ kiểm soát.
2. **Helm tốt hơn:** values cho phép đổi giá trị linh động.
3. **Phân công:** phần mềm bên ngoài (Prometheus...) cài bằng Helm; service của mình quản lý bằng Kustomize.
 
**Bằng chứng từ chính các bài đã làm:**
 
| | Helm | Kustomize |
| --- | --- | --- |
| Đổi một trường **tác giả không mở** | ❌ `replicas` bị im lặng bỏ qua | ✅ patch 6 dòng, thêm được cả trường chưa có |
| Đọc kết quả | Phải dịch `{{ }}`, `range`, `toYaml \| nindent` trong đầu | YAML thuần, `kubectl kustomize` là thấy |
| Namespace | Cờ `-n` lúc gõ lệnh | Ghi trong `kustomization.yaml`, nằm trong Git |
| Lịch sử, rollback | ✅ release, `history`, `rollback`, revision `failed` lưu lại | Dựa hoàn toàn vào Git |
| Đóng gói, phân phối cho người khác | ✅ chart OCI, `--version`, `helm show values` | Yếu (trỏ URL Git) |
| Sinh nhiều thứ giống nhau | ✅ `range` (7 biến `_ADDR` từ một khuôn) | Phải viết từng patch |
| Bật/tắt cả khối | ✅ `{{ if }}` trong template | ✅ component, `$patch: delete` |
| Bẫy đã gặp | Sai key im lặng; list bị thay nguyên; `--dry-run=server` không kiểm tra thật | Component có thể để sót đối tượng (SA loadgenerator) |
 
**Quy tắc chọn:**
- Cài **phần mềm của người khác** (Prometheus, Argo CD, Istio...): **Helm**. Tác giả đã đóng gói, mở sẵn các nút cần chỉnh, có phiên bản rõ ràng.
- Cấu hình **app của mình** theo môi trường: **Kustomize**. YAML thuần, vá được mọi chỗ, mọi thứ nằm trong Git.
- **Kết hợp:** chart thiếu nút → Helm render + Kustomize vá (`--post-renderer`). Argo CD (Lab 3) đọc được cả hai.
- Mỗi môi trường chỉ do **một** công cụ quản lý.
 
_(Prometheus: công cụ thu thập số liệu (metrics) để giám sát, Lab 5. Cài bằng chart Helm `kube-prometheus-stack`.)_
 
---
 
## Tiến độ Lab 2
 
- [x] Phần A chặng 1: values-common/dev/prod, cài dev + prod bằng Helm
- [x] Phần A chặng 2: history, rollback (gặp release hỏng thật)
- [x] Phần A chặng 3: `kubectl edit` rồi `helm upgrade` → còn nếu chart không khai báo trường; conflict nếu có (13/12)
- [x] Phần A chặng 4: tự viết chart nhỏ `mini-boutique` cho frontend + productcatalogservice, cài vào `boutique-mini` (13/12)
- [x] Phá: values sai kiểu dữ liệu, đọc lỗi (13/12)
- [x] Phần B: Kustomize (base + overlays dev/prod, 2 component ở prod, prod frontend 2 replica) (19/12)
- [x] So sánh Helm vs Kustomize (tổng kết, mục 14) (19/12)
- [ ] Đưa HPA `frontend` và metrics-server vào Git → chuyển sang Lab 3 (cài qua Argo CD)
 
**Hoàn thành khi** (theo tài liệu): ✅ dev/prod bằng Helm · ✅ overlays Kustomize · ✅ chart tự viết · ✅ rollback release hỏng
 
**Phần A (Helm) xong 13/12/2026. Phần B (Kustomize) xong 19/12/2026. Lab 2 xong 19/12/2026.**