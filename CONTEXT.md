# CONTEXT: dán vào đầu mỗi cuộc trò chuyện mới

Tôi đang học DevOps theo tài liệu "Kim chỉ nam DevOps với Online Boutique":
https://claude.ai/artifact/MNYNhL5bGd7mZkAUxfED4N

**Đã xong:** Chuẩn bị máy, Lab 1 (11/12/2026)
**Bắt đầu:** Lab 2: Helm và Kustomize

## Cách học tôi muốn

- Đi từng bước nhỏ, không đưa cả loạt lệnh một lúc.
- Cho tôi **đoán trước** khi chạy, rồi so với kết quả thật.
- Sau mỗi bước, giải thích **ý nghĩa** (vì sao, bên dưới xảy ra gì, ngoài đời làm thế nào).
- Khi tôi đoán sai, gợi ý bằng câu hỏi thay vì nói thẳng đáp án.
- Trả lời bằng tiếng Việt.

## Môi trường

- MacBook M3 (arm64), 16GB RAM, **macOS 14** → Homebrew Tier 3, mọi gói build từ mã nguồn (chậm).
- Shell là **bash** → cấu hình trong `~/.bash_profile` (không phải `.zshrc`).
- OrbStack, giới hạn RAM 8GB. **Có cluster CÔNG VIỆC `orbstack`** → không bao giờ Quit OrbStack.
- Cluster học: kind `boutique` (1 control-plane, 2 worker, Kubernetes v1.37.0), kubeconfig riêng `~/.kube/boutique`.
- Công cụ: kubectl 1.37.3 (Kustomize 5.8.1), kind 0.33, **helm v4.3.2**, k9s 0.51, skaffold 2.25, jq 1.8.2.
- Thư mục: `~/Documents/Projects/Personal/devops/`
  - `boutique-platform/` (repo cấu hình của tôi: `kind/kind-config.yaml`, `NOTES.md`)
  - `microservices-demo/` (fork của Google, commit gốc `c7cb6d5b`)
- GitHub: `giangtran8396`, remote SSH, email cá nhân đặt riêng cho từng repo.

## study-on / study-off

```bash
alias study-on='cd ~/Documents/Projects/Personal/devops && export KUBECONFIG=~/.kube/boutique && export PS1="[STUDY kind-boutique] $PS1" && docker start $(docker ps -aq --filter "label=io.x-k8s.kind.cluster=boutique") && kubectl get nodes'
alias study-off='pkill -f "kubectl port-forward"; docker stop $(docker ps -q --filter "label=io.x-k8s.kind.cluster=boutique")'
```

- **Mỗi Terminal mới phải `study-on`.** Không có `[STUDY kind-boutique]` thì không chạy lệnh thay đổi.
  (Đã từng quên → `kubectl delete` chạy vào cluster công việc, may không tìm thấy gì.)
- Sau `study-on`, API server có thể báo `Forbidden` 30–60s đầu (chưa nạp RBAC) → đợi.

## Trạng thái cluster hiện tại

- Online Boutique deploy bằng `kubectl apply -f microservices-demo/release/kubernetes-manifests.yaml`
  vào namespace `default` (12 Deployment, 12 Service, 11 ServiceAccount).
- metrics-server đã cài (có patch `--kubelet-insecure-tls`).

### Drift: đang lệch khỏi file YAML, cần đưa vào Git ở Lab 2

| Thay đổi | Lý do | Làm bằng |
|---|---|---|
| `cartservice` memory: limits **256Mi**, requests **128Mi** (gốc 128Mi/64Mi) | Gốc bị OOMKilled (.NET dùng ~134Mi) | `kubectl set resources` |
| HPA `frontend`: cpu 50%, min 1, max 5 | Lab 1 bước 5 | `kubectl autoscale` |
| metrics-server + `--kubelet-insecure-tls` | Cần cho HPA / `kubectl top` | `kubectl apply` + `patch` |

`kubectl apply` lại file gốc sẽ đưa `cartservice` về 128Mi → OOMKilled lại.

## Đã học ở Lab 1 (tóm tắt)

Deployment → ReplicaSet → Pod → Container; rolling update; pod-template-hash và dùng lại ReplicaSet;
revision/rollout undo; taint NoSchedule; readiness vs liveness (rủi ro khi giống hệt nhau); requests vs limits
(CPU bóp, RAM giết, exit 137); securityContext 2 tầng; emptyDir; HPA (công thức, dung sai 10%,
chờ 5 phút khi giảm); cascading failure vs graceful degradation; `--dry-run=server`; `set env` áp dụng cả initContainer;
drift và last-applied-configuration. Chi tiết trong `boutique-platform/NOTES.md`.

## Câu hỏi mở

- Vì sao `cartservice` 128Mi chạy được trên GKE mà OOM trên kind/arm64?
- `frontend` thoát với `Error` khi nhận SIGTERM → graceful shutdown (xem lại ở Lab 7).
