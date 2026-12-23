# 高可用性と kubeadm によるクラスタ構築

- 学習日: 記録なし（元ノート最終更新日 2026-05-11）
- CKA 分野: Infrastructure / 高可用性と kubeadm によるクラスタ構築
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

高可用性を考えるときは、API Server の負荷分散、etcd の過半数、コントローラーのリーダー選出を分ける。構築時にはノード、Pod、Service の各ネットワークが重ならないよう設計する。

| 構成要素 | 冗長化のポイント |
| --- | --- |
| kube-apiserver | 複数台にロードバランサーから振り分ける |
| etcd | メンバーの過半数が稼働できる台数を選ぶ |
| scheduler と controller-manager | リーダー選出で処理を引き継ぐ |

## 2. HA構成

### kube-apiserver

- アクティブ／アクティブ
- ロードバランサーで負荷分散

### etcd

- 通常は奇数台で構成し、過半数の稼働を維持する。以下は旧版の構成メモで、URL はダミー。

```bash
wget -q --https-only "https://example.invalid/etcd-v3.3.9-linux-amd64.tar.gz"

tar -xvf etcd-v3.3.9-linux-amd64.tar.gz

mv etcd-v3.3.9-linux-amd64/etc* /usr/local/bin/

mkdir -p /etc/etcd /var/lib/etcd

cp ca.pem kubernetes-key.pem kubernetes.pem /etc/etcd/
```

```bash
etcd.service
--initial-cluster=peer-1=https://xxx:2380,peer-2=https://yyy:2380
```

```bash
etcdctl put name john

etcdctl get name
```

### kube-scheduler / kube-controller-manager

- アクティブ／スタンバイ
- Leader Electionでリーダーが選出される

## 3. kubeadmで構成する

### sysctlでカーネルの設定

- `/etc/sysctl.d/k8s.conf`に設定

```bash
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

```bash
# 設定を反映
sudo sysctl --system
```

### kubeadm/kubeletのインストール

```bash
# パッケージ更新
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# kubernetesパッケージの登録
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update

# kubectl, kubeadm, kubelet
sudo apt-get install -y kubelet=1.35.0-1.1 kubeadm=1.35.0-1.1 kubectl=1.35.0-1.1
```

### クラスター作成

```bash
sudo kubeadm init \
  --apiserver-advertise-address="10.244.105.153" \
  --apiserver-cert-extra-sans=controlplane \
  --pod-network-cidr=172.17.0.0/16 \
  --service-cidr=172.20.0.0/16
```

- kubeconfigの設定

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
```

- クラスター参加（トークンと CA ハッシュは置換済み）

```bash
kubeadm join 10.244.105.153:6443 --token <TOKEN> \
        --discovery-token-ca-cert-hash sha256:<CA_HASH>
```

## 4. CKA 想定問題と解答

### Q1. etcd が 3 台なら何台の停止まで過半数を維持できるか。

<details>
<summary>解答</summary>

過半数は 2 台。1 台の停止なら 2 台が残る。2 台が停止すると 1 台しか残らない。

</details>

### Q2. 初期化後に管理端末から接続先を確認するには？

<details>
<summary>解答</summary>

管理用 kubeconfig を適切に配置し、`kubectl config current-context` と `kubectl cluster-info` を確認する。続いて `kubectl get nodes` で参加状態を見る。

</details>

## 5. 復習チェック

- [ ] 各コンポーネントの冗長化方式を説明する
- [ ] init と join の実行先を区別する

## 参考資料

- [Kubernetes 公式ドキュメント（Infrastructure）](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

[学習ノート一覧に戻る](../../README.md)
