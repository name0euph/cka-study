# 証明書とアクセス制御

- 学習日: 記録なし（元ノート最終更新日 2026-05-12）
- CKA 分野: Security / 証明書とアクセス制御
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

API 操作は kubeconfig の接続先と利用者を確かめ、次に要求する動詞とリソースを RBAC に照らす。Pod の実行権限は securityContext、通信の許可範囲は NetworkPolicy で確認する。

| 確認したいこと | 参照先 |
| --- | --- |
| どの利用者で接続するか | kubeconfig の current-context と user |
| どの操作が許可されるか | RoleBinding の subjects と roleRef、参照先の rules |
| Pod がどの主体として API を呼ぶか | `spec.serviceAccountName` |

## 2. TLS証明書・キーの確認

```bash
# kube-apiserver
cat /etc/systemd/system/kube-apiserver.service
cat /etc/kubernetes/manifests/kube-apiserver.yaml

openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

# etcd
cat /etc/kubernetes/manifests/etcd.yaml

journalctl -u etcd.service -l
crictl ps -a
crictl logs 87fc
```

## 3. Certificate API

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: akshay
spec:
  request: <BASE64_CSR>
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - digital signature
  - client auth
```

- CSR の Base64 エンコード

```bash
cat xxx.csr | base64 -w 0
```

- 承認/拒否

```bash
kubectl certificate approve <csr-name>

kubectl certificate deny <csr-name>
```

## 4. Webhook 用 TLS Secret

```bash
kubectl create secret tls webhook-server-tls \
 --cert=/root/keys/webhook-server-tls.crt \
 --key=/root/keys/webhook-server-tls.key \
 -n webhook-demo
```

## 5. kubeconfig

```bash
# configの確認
kubectl config view

# Config設定
kubectl config use-context <context-name>
kubectl config use-context <context-name> --kubeconfig <config-name>
```

```yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    server: https://<コントロールプレーンのIP>:6443
    certificate-authority-data: <BASE64エンコードされたCA証明書>
  name: my-cluster
users:
- name: my-user
  user:
    client-certificate-data: <BASE64エンコードされたクライアント証明書>
    client-key-data: <BASE64エンコードされた秘密鍵>
contexts:
- context:
    cluster: my-cluster
    user: my-user
  name: my-context
current-context: my-context
```

```bash
kubectl proxy
```

## 6. 認可

- kube-apiserverの認可設定

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --authorization-mode=Node,RBAC
```

### RBAC

- Role
    - 特定の名前空間内のみ

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""] # コアAPIグループ（Pod, Service, ConfigMapなど）は空文字で指定
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane # 認証済みのユーザー名
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader # 紐付けるRoleの名前
  apiGroup: rbac.authorization.k8s.io
```

- 確認

```bash
# janeユーザーとして、default名前空間のpodをリストできるか確認
kubectl auth can-i list pods --as jane -n default
```

- ClusterRole

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  # namespace 指定は不要（クラスターレベルのリソースのため）
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "watch", "list"]
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-nodes-global
subjects:
- kind: User
  name: dev-user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole # ここも ClusterRole を指定
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

### Service Account

```bash
kubectl create serviceaccount <sa-name>
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-serviceaccount
  namespace: default
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-name
spec:
  serviceAccountName: my-serviceaccount
```

- token生成

```bash
kubectl create token <sa-name>
```

または、Pod内にtokenとCA証明書は自動でマウントされる。
- /var/run/secrets/kubernetes.io/serviceaccount/token
- /var/run/secrets/kubernetes.io/serviceaccount/ca.crt

権限確認の例。レスポンス本文に Secret が含まれるため、HTTP ステータスだけを表示する。

```bash
# APIコールしてみる
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
NAMESPACE=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

curl -sS -o /dev/null -w "%{http_code}\n" --cacert "$CACERT" -H "Authorization: Bearer $TOKEN" https://kubernetes.default.svc/api/v1/secrets
curl -sS -o /dev/null -w "%{http_code}\n" --cacert "$CACERT" -H "Authorization: Bearer $TOKEN" https://kubernetes.default.svc/api/v1/namespaces/${NAMESPACE}/secrets
```

## 7. Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-name
spec:
  securityContext:
    runAsUser: 1000 # 実行ユーザーの指定
  containers:
  - name: app
    image: nginx
    securityContext:
      allowPrivilegeEscalation: false # 追加の権限昇格を抑止
      capabilities: # Linux機能の細分化
        add: ["MAC_ADMIN"]
        drop: ["ALL"]
```

## 8. Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-access
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web        # このポリシーを適用する対象Pod
  policyTypes:
  - Ingress           # 受信通信を制限対象にする
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: db    # role=dbラベルを持つPodからの通信だけを許可
    - ipBlock:
        cidr: 192.168.11.0/24
```

## 9. CRD（定義の抜粋）

```yaml
apiVersion: apiextension.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: flighttickets.flights.com
spec:
  scope: Namespaced
  group: flights.com
```

## 10. CKA 想定問題と解答

### Q1. jane が default で Pod を一覧できるか確認せよ。

<details>
<summary>解答</summary>

代理実行権限がある環境で `kubectl auth can-i list pods --as=jane -n default` を実行する。RoleBinding の subjects と roleRef も確認する。

</details>

### Q2. 同じ権限を別の Namespace にも付与するには？

<details>
<summary>解答</summary>

共通のルールを ClusterRole に定義し、対象の各 Namespace に RoleBinding を作る。対象外の Namespace でも can-i で確認する。

</details>

## 11. 復習チェック

- [ ] CSR の申請内容と承認状態を確認する
- [ ] ServiceAccount とユーザーを区別する

## 参考資料

- [Kubernetes 公式ドキュメント（Security）](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

[学習ノート一覧に戻る](../../README.md)
