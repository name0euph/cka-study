# CKA 学習ノート

章名から各ノートに移動できる。各章の末尾には、学習用に作成した想定問題と折りたたみ式の解答、復習チェックを収録した。

| 章 | ノート | 主なテーマ |
| --- | --- | --- |
| 01 | [クラスタの構成と基本操作](notes/cluster-architecture/core-concepts.md) | Core Concepts |
| 02 | [Pod の配置とリソース管理](notes/workloads-scheduling/scheduling.md) | Scheduling |
| 03 | [メトリクスとコンテナログの確認](notes/troubleshooting/logging-monitoring.md) | Logging and Monitoring |
| 04 | [アプリケーションの更新とスケーリング](notes/workloads-scheduling/application-lifecycle.md) | Application Lifecycle Management |
| 05 | [ノード保守と etcd のバックアップ](notes/cluster-architecture/cluster-maintenance.md) | Cluster Maintenance |
| 06 | [証明書とアクセス制御](notes/cluster-architecture/security.md) | Security |
| 07 | [永続ボリュームと StorageClass](notes/storage/persistent-volumes.md) | Storage |
| 08 | [Linux ネットワークと Kubernetes の通信経路](notes/services-networking/networking.md) | Network |
| 09 | [高可用性と kubeadm によるクラスタ構築](notes/cluster-architecture/infrastructure.md) | Infrastructure |
| 10 | [Helm と Kustomize による構成管理](notes/cluster-architecture/helm-kustomize.md) | Package Manager |
| 11 | [クラスタ障害の切り分け](notes/troubleshooting/cluster-diagnostics.md) | Troubleshooting |

## 読み方

- 章の順序と英語名は元の学習記録に合わせた。第 6 章には無題だった Webhook 用 TLS Secret のメモも含む。
- コマンド例では `k` を `kubectl` に展開した。YAML には設定の抜粋も含む。山括弧で囲んだ値は演習環境に合わせて置き換える。
- パッケージのバージョン、IP アドレス、ファイルパスは学習時の例。変更や削除を伴うコマンドは対象のコンテキストと Namespace を確認し、演習環境で使う。
