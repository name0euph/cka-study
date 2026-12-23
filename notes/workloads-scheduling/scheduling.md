# Pod の配置とリソース管理

- 学習日: 記録なし（元ノート最終更新日 2026-05-14）
- CKA 分野: Scheduling / Pod の配置とリソース管理
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

Pending の Pod はまず Events を読む。配置候補が少ない場合はラベルと taint、容量不足の場合は requests を調べる。Admission で作成自体が拒否された場合は、先に拒否理由を確認する。

| 配置の条件 | 設定の効果 |
| --- | --- |
| nodeSelector | 指定したラベルがすべて一致するノードを選ぶ |
| nodeAffinity | 式で候補を絞ったり優先順位を付けたりする |
| tolerations | 一致する taint を許容する |
| topologySpreadConstraints | ゾーンやノード間で Pod の偏りを抑える |

## 2. 手動スケジューリング

```yaml
spec:
    containers:
    - name: nginx
    nodeName: node01
```

```yaml
apiVersion: v1
kind: Binding
target:
    apiVersion: v1
    kind: Node
    name: node02
```

## 3. Taint と Toleration

- node側

```bash
# ノードへのテイント 一致する toleration を持たない Pod の配置を制限する
kubectl taint nodes node-name {key}={value}:{taint-effect}
```

- pod側

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app
spec:
    containers:
    - name: nginx
      image: nginx
    tolerations:
    - key: "app"
      operator: "Equal"  # Exists の場合は value を省略
      value: "blue"
      effect: "NoSchedule"
```

### taint-effect

- NoSchedule
    - スケジュールしない
- PreferNoSchedule
    - 可能な限り配置を避ける
- NoExecute
    - 許容しない実行中の Pod も退避対象になる

## 4. Node Selectors

- node側

```bash
kubectl label nodes node-name size=Large
```

- pod側

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app
spec:
    containers:
    - name: nginx
      image: nginx
    nodeSelector:
        size: Large
```

- 複雑な条件には nodeAffinity を使う。

## 5. Node Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app
spec:
    containers:
    - name: nginx
      image: nginx
    affinity:
        nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: color
                    operator: In
                    values:
                    - blue
```

- requiredDuringSchedulingIgnoredDuringExecution
    - スケジューリング時必須、配置後のラベル変更だけでは退避しない
- preferredDuringSchedulingIgnoredDuringExecution
    - スケジューリング時はできれば配置、配置後のラベル変更だけでは退避しない

## 6. `topologySpreadConstraints`

```yaml
# Podレベルの設定
spec:
  topologySpreadConstraints:
  - maxSkew: 1  # ゾーン間で許容する偏り
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/instance: karpenter
        app.kubernetes.io/name: karpenter
```

## 7. Resource

```yaml
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests: {cpu: 100m}
      limits: {cpu: 500m}
```

- デフォルトを設定

```yaml
apiVersion: v1
kind: LimitRange
spec:
    limits:
    - default: # Limit
          cpu: 500m
      defaultRequest: # Request
          cpu: 500m
      max:
          cpu: "1"
      min:
          cpu: 100m
      type:
          Container
```

- ResourceQuota

```yaml
apiVersion: v1
kind: ResourceQuota
spec:
    hard:
        requests.cpu: 4
        requests.memory: 4Gi
        limits.cpu: 10
        limits.memory: 10Gi
```

- 単独 Pod の編集が拒否されたときの再作成例（停止を伴う。管理下の Pod は管理元を編集する）
    - `edit`で変更しエラーになるが、`/tmp/x.yaml` にマニフェストが出力される
    - `kubectl replace -f /tmp/x.yaml --force` で上書き

## 8. DaemonSets

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
  labels:
    app: blue
spec:
  selector:
    matchLabels:
      app: blue
  template:
    metadata:
      labels:
        app: blue
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

## 9. Static Pods

- コントロールプレーンではなく、kubeletに直接制御される
- kube-apiが立ち上がる前に、ノード単体でPodを動かす必要があるため
- kubeletの設定ファイル(/var/lib/kubelet/config.yaml)にパスを指定する

```yaml
# /var/lib/kubelet/config.yaml の中身
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
staticPodPath: /etc/kubernetes/manifests  # ← ここを好きなパスに変更
```

- 現在動いているものを確認する

```bash
ps -ef | grep kubelet | grep --color pod-manifest-path

grep staticPodPath /var/lib/kubelet/config.yaml

# 反映するにはkubeletを再起動する
sudo systemctl restart kubelet
```

## 10. Priority Classes

```bash
kubectl get priorityclass
```

- valueが大きいほど優先度が高い
    - 最大10億で、それを超える数値はKubernetesシステム自体を動かすための予約済みクラス
- 横取り（プリエンプション）ポリシー
    - PreemptLowerPriority
        - 優先度の低いPodは追い出される
    - Never
        - 横取りしない

- Priority Class側

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
    name: high-priority
value: 1000000000
preemptionPolicy: PreemptLowerPriority  # または Never
```

- Pod側

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app
spec:
    containers:
    - name: nginx
      image: nginx
    priorityClassName: high-priority
```

## 11. QoS

| QoS | CPU とメモリの設定例 |
| --- | --- |
| Guaranteed | 各コンテナで CPU・メモリ両方の requests と limits を同じ値にする |
| Burstable | 一部だけ指定するなど、他の 2 クラスに該当しない |
| BestEffort | CPU・メモリの requests と limits をどちらも指定しない |

ノードのリソース不足時は、実使用量が requests を超えているか、Pod の優先度はどうかも確認する。

## 12. Multiple Schedulers

- Scheduler側

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
leaderElection:
    leaderElect: true
    resourceNamespace: kube-system
    resourceName: lock-object-my-scheduler
```

- リーダー選出は実際にスケジュールを行う権限を持つ1台を決定する仕組み
    - 現在のリーダーを確認する (`kubectl get lease -n kube-system`)

```yaml
apiVersion: v1
kind: Pod
# 省略
spec:
    containers:
    - command:
        - /usr/local/bin/kube-scheduler
        - --config=/etc/kubernetes/my-scheduler/my-scheduler-config.yaml
```

- Pod側

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app
spec:
    containers:
    - name: nginx
      image: nginx
    schedulerName: my-scheduler
```

## 13. Admission Controllers

- RBAC

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default   # 権限を適用するネームスペース
  name: pod-reader     # このRoleの名前
rules:
- apiGroups: [""]      # Coreグループ（Podなどはここ）を指定
  resources: ["pods"]  # 対象となるリソース
  verbs: ["get", "list", "watch"] # 許可する操作（読み取りのみ）
```

- Admission Controller
    - RBACより柔軟にAPIリクエストの検証・拒否・修正を行う
    - 一覧の出力
        - `kubectl exec kube-apiserver -n kube-system -- kube-apiserver -h | grep enable-admission-plugins`
    - 有効化
        - kube-apiserverの`spec.containers.command[]`に、`--enable-admission-plugins=<>`で指定する

### 例

- LimitRanger
    - ネームスペースに設定された `LimitRange` を参照し、Podにリソース制限（CPU/メモリ）が設定されていない場合に、デフォルト値を自動で設定（修正）
- ResourceQuota
    - ネームスペースごとのリソース使用量を監視し、クォータ（上限）を超えるリクエストを拒否
- Pod Security Admission
    - 特権コンテナなどセキュリティリスクのあるPodを禁止
    - ネームスペースに `pod-security.kubernetes.io/enforce: restricted` などのラベルで基準を指定する
- ImagePolicyWebhook
    - イメージの検証に特化した専用の仕組み

```yaml
apiVersion: v1
kind: Pod
metadata:
    # 省略
    name: kube-apiserver-controlplane
    namespace: kube-system
spec:
    containers:
    - command:
        - kube-apiserver
        # 省略
        - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml
        - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
      volumeMounts:
      - mountPath: /etc/kubernetes/imgvalidation
        name: admission-config
        readOnly: true
    volumes:
    - name: admission-config
      hostPath:
        path: /etc/kubernetes/imgvalidation
        type: DirectoryOrCreate

```

- NamespaceLifecycle
    - NSの存在チェック（NamespaceExistsと同様）
    - 削除中NSにリソースが作られないように保護
    - システムNS（`default`, `kube-system`, `kube-public`）を保護
    - 以下は非推奨のAdmission Controller
        - NamespaceAutoProvision
            - NSがなければ自動で作る。Mutating系のAdmission Controller
        - NamespaceExists
            - 指定されたネームスペースがなければチェックする。Validation系のAdmission Controller

### カスタム

- Validating/Mutating Admission Controller
    - REST APIでカスタムWebhookサーバーを構成できる
- サーバー側

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: "my-validation-webhook"
webhooks:
  - name: "check-pod-policy.example.com" # 識別用の一意な名前
    rules:
      - apiGroups: [""]                # 対象のAPIグループ（Coreは""）
        apiVersions: ["v1"]            # 対象のバージョン
        operations: ["CREATE"]         # 対象となる操作（CREATE, UPDATE, DELETEなど）
        resources: ["pods"]            # 対象となるリソース
        scope: "Namespaced"            # Cluster または Namespaced
    clientConfig:
      service:                         # Webhookサーバーの接続先
        namespace: "webhook-namespace"
        name: "webhook-service"
        path: "/validate"              # Webhookサーバーが待ち受けているパス
        port: 443
      caBundle: "Ci0tLS0tQk..."        # Webhook サーバーの検証に使う CA バンドル（Base64）
    admissionReviewVersions: ["v1"]    # 送信するAdmissionReviewのバージョン
    sideEffects: None                  # 副作用の有無（検証用なら通常None）
    timeoutSeconds: 5                  # タイムアウト時間（1-30秒）
```

## 14. CKA 想定問題と解答

### Q1. app=blue:NoSchedule のノードだけに配置したい。toleration だけで足りるか。

<details>
<summary>解答</summary>

toleration はその taint を許容する。他のノードも候補に残るため、対象だけに付けたラベルを nodeSelector または必須の nodeAffinity で指定する。

</details>

### Q2. API Server が停止した状態で Static Pod の定義を探すには？

<details>
<summary>解答</summary>

対象ノードで `grep staticPodPath /var/lib/kubelet/config.yaml` を実行し、指定ディレクトリのマニフェストと kubelet のログを照合する。

</details>

## 15. 復習チェック

- [ ] 必須条件と優先条件を使い分ける
- [ ] requests、Quota、優先度の違いを説明する

## 参考資料

- [Kubernetes 公式ドキュメント（Scheduling）](https://kubernetes.io/docs/concepts/scheduling-eviction/)

[学習ノート一覧に戻る](../../README.md)
