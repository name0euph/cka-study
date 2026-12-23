# Helm と Kustomize による構成管理

- 学習日: 記録なし（元ノート最終更新日 2026-05-11）
- CKA 分野: Package Manager / Helm と Kustomize による構成管理
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

Helm では Chart と values からリリースを管理する。Kustomize では共通定義を base に置き、環境固有の差分を overlay に置く。どちらも適用前に生成結果を確認できる。

| 目的 | Helm | Kustomize |
| --- | --- | --- |
| 適用前の確認 | `helm template` | `kubectl kustomize` |
| 反映 | `helm install` または `helm upgrade` | `kubectl apply -k` |
| 変更を戻す | 履歴からリビジョンを指定して rollback | 以前の定義に戻して再適用 |

## 2. Helm

### インストール

```bash
sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

### コマンドチートシート

- リポジトリ操作

```bash
# repo 追加
helm repo add bitnami https://charts.bitnami.com/bitnami

# repo 一覧
helm repo list

# repo 更新
helm repo update

# chart 検索
helm search repo nginx
helm search hub nginx
```

- Chart を取得・確認

```bash
# 展開してダウンロード
helm pull --untar bitnami/nginx

## values.yaml を見る
helm show values bitnami/nginx
```

- インストール

```bash
# values ファイル指定
helm install my-nginx bitnami/nginx -f values.yaml

# 生成 YAML を確認
helm template my-nginx bitnami/nginx -f values.yaml
```

- Release 確認

```bash
# release 一覧
helm list

# manifest 確認
helm get manifest my-nginx
```

- Upgrade

```bash
# values 指定で更新
helm upgrade my-nginx bitnami/nginx -f values.yaml

# 失敗時に自動 rollback
helm upgrade my-nginx bitnami/nginx --atomic
```

- Rollback / 履歴

```bash
# revision 履歴
helm history my-nginx

# 1つ前など特定 revision に戻す
helm rollback my-nginx 1
```

- アンインストール

```bash
# release 削除
helm uninstall my-nginx
```

## 3. Kustomize

### ディレクトリ構成

```
my-app/
├── base/
│ ├── deployment.yaml
│ ├── service.yaml
│ ├── configmap.yaml
│ └── kustomization.yaml
│
└── overlays/
    ├── dev/
    │ ├── kustomization.yaml
    │ └── patch.yaml
    │
    ├── staging/
    │ ├── kustomization.yaml
    │ └── patch.yaml
    │
    └── prod/
      ├── kustomization.yaml
      └── patch.yaml
```

- `base/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namePrefix: pre-
nameSuffix: -dev

namespace: default

labels:
- pairs:
    app: my-app

images:
  - name: postgres
    newName: mysql # imageの更新

resources:
  - deployment.yaml
  - service.yaml
```

- `overlays/dev/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - path: patch.yaml
```

### インストール

```bash
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash
```

### コマンド

```bash
# 生成するYAMLを確認する
kustomize build overlays/dev

# 適用
kustomize build overlays/dev | kubectl apply -f -
kubectl apply -k overlays/dev

# 削除
kustomize build overlays/dev | kubectl delete -f -
kubectl delete -k overlays/dev
```

### patch

- json6902 patch

```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      # metadata.nameの書き換え
      - op: replace
        path: /metadata/name
        value: web-deployment
```

- Strategic Merge

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  template:
    spec:
      containers:
        - name: memcached
          $patch: delete
```

### Components

```yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
resources:
  - keycloak-depl.yaml
  - keycloak-service.yaml

patches:
  - path: api-patch.yaml
```

## 4. CKA 想定問題と解答

### Q1. values.yaml を反映した生成結果だけを確認せよ。

<details>
<summary>解答</summary>

`helm template my-nginx bitnami/nginx -f values.yaml` で出力し、変更する項目を確認する。

</details>

### Q2. dev だけに変更を加え、適用前に差分を確認せよ。

<details>
<summary>解答</summary>

`overlays/dev` にパッチを登録し、`kubectl kustomize overlays/dev` で生成結果、`kubectl diff -k overlays/dev` でクラスタとの差分を見る。

</details>

## 5. 復習チェック

- [ ] history で rollback 先を選ぶ
- [ ] base と overlay の関係を説明する

## 参考資料

- [Kubernetes 公式ドキュメント（Package Manager）](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)

- [Helm 公式ドキュメント](https://helm.sh/docs/)

[学習ノート一覧に戻る](../../README.md)
