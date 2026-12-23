# クラスタの構成と基本操作

- 学習日: 記録なし（元ノート最終更新日 2026-05-06）
- CKA 分野: Core Concepts / クラスタの構成と基本操作
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

Pod の実行までを追うときは、配置先を選ぶ scheduler と、そのノードでコンテナを起動する kubelet に注目する。Deployment は ReplicaSet を通して Pod 数を維持し、Service はラベルで対象を選ぶ。

| 操作対象 | 確認するポイント |
| --- | --- |
| Pod | コンテナの状態と Ready、再起動回数 |
| ReplicaSet | 指定した Pod 数と現在の Pod 数 |
| Deployment | 更新中の ReplicaSet とロールアウト履歴 |

## 2. コントロールプレーンとワーカーノード

- Control Plane
    - etcd
    - kube-apiserver
    - controller-manager
    - kube-scheduler
- Worker
    - kubelet
    - kube-proxy

-  コンテナランタイム
    - kubernetes → CRI →上位のランタイム → OCI →下位のランタイム

## 3. 共通コマンド

- dry-runオプション

```bash
--dry-run=client -o yaml
```

- マニフェストを使った操作（`replace --force` は削除と再作成を伴う）

```bash
# 作成
kubectl create -f xxx.yaml

# 更新
kubectl replace -f xxx.yaml

# 強制変更
kubectl replace --force -f xxx.yaml

# 作成/更新
kubectl apply -f xxx.yaml
```

- Selector

```bash
kubectl get pods --selector app=App1
```

- 説明

```bash
kubectl api-resources

kubectl explain <api>
kubectl explain <api> --recursive
```

## 4. Pod・ReplicaSet・Deployment

- Podを直接立てる

```bash
kubectl run nginx --image nginx
```

- 変更する

```bash
kubectl set image deploy nginx nginx=nginx:1.18
```

- スケーリングさせる

```bash
kubectl scale deploy/nginx --replicas=0
```

```yaml
spec:
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: nginx
        image: nginx
```

## 5. Service

- ClusterIP
- NodePort
- LoadBalancer

```bash
kubectl expose deploy nginx --port 80
```

## 6. Namespace

```bash
kubectl config set-context --current --namespace=dev
```

## 7. CKA 想定問題と解答

### Q1. nginx の Pod 定義を作成せずに YAML として保存せよ。

<details>
<summary>解答</summary>

`kubectl run nginx --image=nginx --dry-run=client -o yaml > nginx.yaml`。保存したファイルの kind とイメージを確認する。

</details>

### Q2. Service の接続先が空なら何を比較するか。

<details>
<summary>解答</summary>

`kubectl describe svc nginx` の Selector と `kubectl get pods --show-labels` のラベルを比較する。Pod の Ready 状態も見る。

</details>

## 8. 復習チェック

- [ ] Pod と Deployment の管理範囲を説明する
- [ ] Namespace を切り替えて対象を確かめる

## 参考資料

- [Kubernetes 公式ドキュメント（Core Concepts）](https://kubernetes.io/docs/concepts/overview/components/)

[学習ノート一覧に戻る](../../README.md)
