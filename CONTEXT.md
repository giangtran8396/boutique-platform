CONTEXT: dán vào đầu mỗi cuộc trò chuyện mới

Tôi đang học DevOps theo tài liệu "Kim chỉ nam DevOps với Online Boutique": https://claude.ai/artifact/MNYNhL5bGd7mZkAUxfED4N

Đã xong: Chuẩn bị máy, Lab 1 (11/12/2026), Lab 2 Helm + Kustomize (19/12/2026)
Bắt đầu: Lab 3: CI với GitHub Actions, GitOps với Argo CD

Cách học tôi muốn
Đi từng bước nhỏ, mỗi tin nhắn một ý chính, không đưa cả loạt lệnh một lúc.
Cho tôi đoán trước khi chạy, rồi so với kết quả thật.
Sau mỗi bước, giải thích ý nghĩa (vì sao, bên dưới xảy ra gì, ngoài đời làm thế nào).
Khi tôi đoán sai, gợi ý bằng câu hỏi thay vì nói thẳng đáp án.
Bớt chuyện bên lề; nhiều quá thì tôi bị ngợp.
Trả lời bằng tiếng Việt.
Lệnh nhiều dòng: tôi hay dán thành một dòng → ưu tiên lệnh một dòng, tránh \.
Môi trường
MacBook M3 (arm64), 16GB RAM, macOS 14 → Homebrew Tier 3, mọi gói build từ mã nguồn (chậm).
Shell là bash → cấu hình trong ~/.bash_profile (không phải .zshrc).
OrbStack, giới hạn RAM 8GB. Có cluster CÔNG VIỆC orbstack → không bao giờ Quit OrbStack.
Cluster học: kind boutique (1 control-plane, 2 worker, Kubernetes v1.37.0), kubeconfig riêng ~/.kube/boutique.
Công cụ: kubectl 1.37.3 (Kustomize 5.8.1), kind 0.33, helm v4.3.2 (dùng Server-Side Apply), k9s 0.51, skaffold 2.25, jq 1.8.2.
Thư mục: ~/Documents/Projects/Personal/devops/
boutique-platform/ (repo cấu hình của tôi)
microservices-demo/ (fork của Google, commit gốc c7cb6d5b)
GitHub: giangtran8396, remote SSH, email cá nhân đặt riêng cho từng repo.
study-on / study-off
bash
alias study-on='cd ~/Documents/Projects/Personal/devops && export KUBECONFIG=~/.kube/boutique && export PS1="[STUDY kind-boutique] $PS1" && docker start $(docker ps -aq --filter "label=io.x-k8s.kind.cluster=boutique") && kubectl get nodes'
alias study-off='pkill -f "kubectl port-forward"; docker stop $(docker ps -q --filter "label=io.x-k8s.kind.cluster=boutique")'
Mỗi Terminal mới phải study-on. Không có [STUDY kind-boutique] thì không chạy lệnh thay đổi.
Trước lệnh thay đổi luôn kubectl config current-context (phải ra kind-boutique).
Sau study-on, API server có thể báo Forbidden 30–60s đầu → đợi.
Repo boutique-platform
kind/kind-config.yaml
helm/values-common.yaml # cartService 128Mi/256Mi (dùng chung)
helm/values-dev.yaml # loadGenerator.create: true
helm/values-prod.yaml # loadGenerator.create: false
helm/charts/mini-boutique/ # chart tự viết 0.1.1 (frontend + productcatalogservice)
kustomize/base/ # Google kustomize/base?ref=v0.10.7 + patch cartservice 256Mi
kustomize/overlays/dev/ # namespace boutique-dev, giữ loadgenerator
kustomize/overlays/prod/ # namespace boutique-prod, without-loadgenerator, non-public-frontend, frontend replicas 2
NOTES.md
Trạng thái cluster hiện tại (19/12/2026)
Namespace Quản lý bằng Pod
boutique-dev Kustomize kubectl apply -k kustomize/overlays/dev 12
boutique-prod Kustomize kubectl apply -k kustomize/overlays/prod 12 (frontend × 2)
kube-system metrics-server (+ --kubelet-insecure-tls), cài tay
Không còn release Helm nào (helm uninstall hết; values và chart vẫn trong Git).
default trống (chỉ service/kubernetes). Namespace boutique-mini đã xóa.
RAM ~35% của 8GB (cộng 3 node; cột % của kubectl top nodes đánh giá thấp).
cartservice dùng ~142Mi → limit 256Mi là cần thiết.
Còn nợ (đưa vào Git ở Lab 3, cài qua Argo CD)
HPA frontend (cpu 50%, min 1, max 5): đã xóa khi gỡ Lab 1, chưa có trong Git.
metrics-server + --kubelet-insecure-tls: đang chạy, chưa có trong Git.
ServiceAccount loadgenerator mồ côi ở prod (component Google không xóa).
Câu hỏi mở
Vì sao cartservice 128Mi chạy được trên GKE mà OOM trên kind/arm64? (Manh mối: repo Google lệch nhau, manifest 128Mi, chart 256Mi.)
Chart Helm khác manifest ở 5 service (frontend, currency, payment, productcatalog, redis-cart): khác ở đâu?
frontend thoát với Error khi nhận SIGTERM → graceful shutdown (xem lại ở Lab 7).
Alias study-on nối PS1 mỗi lần chạy (không idempotent) → sửa.

Chi tiết trong boutique-platform/NOTES.md (mục 13 Helm, mục 14 Kustomize).
