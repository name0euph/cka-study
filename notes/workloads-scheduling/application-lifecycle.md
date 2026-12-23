# アプリケーションの更新とスケーリング

- 学習日: 記録なし（元ノート最終更新日 2026-05-16）
- CKA 分野: Application Lifecycle Management / アプリケーションの更新とスケーリング
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

更新の前後で Deployment の履歴と進行状況を確認する。起動失敗なら command、args、設定の参照先を調べる。負荷に対応するときは Pod 数とコンテナ単位のリソース量を分けて考える。

| 変更したいもの | 設定する場所 |
| --- | --- |
| 起動するプログラムと引数 | コンテナの `command` と `args` |
| 外部設定 | `env`、`envFrom`、ボリューム |
| レプリカ数 | Deployment の `replicas` または HPA |
| CPU・メモリの割り当て | コンテナの `resources` または VPA |

## 2. Rolling Update

```bash
# 更新
kubectl apply -f xxx.yaml
kubectl set image deploy/my-app nginx=nginx:1.9.1

# ロールアウトステータス
kubectl rollout status deployment/my-app

# 履歴
kubectl rollout history deployment/my-app

# ロールバック
kubectl rollout undo deployment my-app
```

```
  strategy:
    type: RollingUpdate / Recreate
```

- RollingUpdate
    - maxUnavailable と maxSurge の範囲で段階的に入れ替える
- Recreate
    - 新しいPodを作る前に、動いているすべての古いPodを停止

## 3. 起動時にコマンドを実行する

### Dockerコマンド

```bash
docker run ubuntu [CMD]
docker ps
docker ps -a
```

```dockerfile
CMD ["sleep", "5"] # docker runのコマンドライン上で上書き可能
ENTRYPOINT ["sleep"] # デフォルトコマンド
```

- Entrypoint → spec.containers[].command
- CMD → spec.containers[].args

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ubuntu-sleeper-2
spec:
  containers:
  - name: ubuntu
    image: ubuntu
    command:
    - sleep
    - "5000" # intは""で囲んでstringにする
```

```bash
# argsを引数で渡す
kubectl run webapp-green --image=kodekloud/webapp-color -- --color=green
# commandを引数で渡す
kubectl run webapp-green --image=kodekloud/webapp-color --command -- python app.py --color=green
```

## 4. 環境変数

```yaml
spec:
  containers:
  - name: ubuntu
    image: ubuntu
    env:
    - name: APP_COLOR
      value: pink
    - name: APP_COLOR2
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_COLOR
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: DB_PASSWORD
```

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_MODE: production
```

- コマンドライン

```bash
kubectl create cm config-name --from-literal=key=value
```

- 環境変数に渡す

```yaml
# CMを丸ごと渡す
envFrom:
- configMapRef:
    name: app-config
```

- volumeマウント

```yaml
volumes:
- name: app-config-volume
  configMap:
    name: app-config
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque              # 一般的なデータ用のデフォルトタイプ
data:
  DB_PASSWORD: dXNlci1wYXNzd29yZA==  # "user-password" を Base64化
```

- コマンドライン

```bash
kubectl create secret generic secret-name --from-literal=key=value
```

- 環境変数に渡す

```yaml
# Secret の全キーを渡す
envFrom:
- secretRef:
    name: app-secret
```

- volumeマウント

```yaml
volumes:
- name: app-secret-volume
  secret:
    secretName: app-secret
```

## 5. マルチコンテナ

### パターン

- Co-located
    - 起動順序なし

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  containers:
  - name: webapp
    image: webapp
  - name: main-app
    image: main-app
```

- InitContainer

```yaml
spec:
  containers:
  - name: webapp
    image: webapp
  initContainers:
  - name: main-app
    image: main-app # job
```

- サイドカー
    - 起動順序あり

```yaml
spec:
  containers:
  - name: webapp
    image: webapp
  initContainers:
  - name: main-app
    image: main-app
    restartPolicy: Always # 常に実行される
```

## 6. オートスケーリング

### Horizontal Pod Autoscaling

- Requestに対する使用率に応じて水平スケーリングを行う
- デフォルトではmetrics serverに依存

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa-config
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp          # 対象とするDeployment名
  minReplicas: 1          # 最小Pod数
  maxReplicas: 5          # 最大Pod数
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50 # CPU使用率が50%を超えたらスケールアウト
```

- コマンドライン

```bash
kubectl autoscale deploy webapp --cpu-percent=50 --min 1 --max=5
```

### Vertical Pod Autoscaling

- 主要コンポーネント
    - Recommender
        - 過去の使用状況メトリクスから必要リソースの推奨量を計算
    - Updater
        - 推奨値に基づいて、自動的にPodを再起動させる
    - Admission Controller
        - 再起動時に推奨値にサイズを変更する

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: my-app           # 対象のDeployment名
  updatePolicy:
    updateMode: "Auto"     # 更新モード
```

- 更新モード
    - Auto
        - 推奨値に合わせて自動で再起動してリソース設定を適用する
    - Initial
        - Podの新規作成時のみ推奨値を適用する
    - Off
        - レコメンドだけ行う
- 使い時
    - リソース見積もりが難しいアプリ
    - 水平スケールできないシングルトンアプリ

### In-place Resize

- Podを再起動することなく、コンテナのCPU・メモリ割り当てを変更できる機能

```yaml
# リソース変更時のポリシー設定
resizePolicy:
- resourceName: cpu
  restartPolicy: RestartNotRequired
- resourceName: memory
  restartPolicy: RestartNotRequired
```

- resizePolicy
    - RestartNotRequired (デフォルト)
        - コンテナを動かしたままリソース変更
    - RestartContainer
        - リソース変更を適用するために再起動

## 7. CKA 想定問題と解答

### Q1. my-app の直前のリビジョンへ戻し、完了を確認せよ。

<details>
<summary>解答</summary>

`kubectl rollout history deploy/my-app` で戻り先を確認し、`kubectl rollout undo deploy/my-app` の後に `kubectl rollout status deploy/my-app` を実行する。

</details>

### Q2. イメージの ENTRYPOINT を維持して引数だけ変えるには？

<details>
<summary>解答</summary>

コンテナの `args` だけ指定し、`command` は省略する。たとえば ENTRYPOINT が sleep なら `args: ["30"]` で 30 秒待つ。

</details>

## 8. 復習チェック

- [ ] ConfigMap と Secret を環境変数やファイルで渡す
- [ ] HPA と VPA の変更対象を説明する

## 参考資料

- [Kubernetes 公式ドキュメント（Application Lifecycle Management）](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

[学習ノート一覧に戻る](../../README.md)
