# Linux ネットワークと Kubernetes の通信経路

- 学習日: 記録なし（元ノート最終更新日 2026-05-16）
- CKA 分野: Network / Linux ネットワークと Kubernetes の通信経路
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

通信経路を送信元から順に追う。インターフェース、経路、名前解決を個別に調べ、HTTP だけが失敗する場合は Gateway のリスナーと HTTPRoute の条件を照合する。

| 症状 | 調査の入口 |
| --- | --- |
| IP アドレスなら届く | Pod の DNS 設定と Service 名、Namespace |
| Pod IP に届かない | 経路、リンク状態、CNI のログと通信制限 |
| 特定の URL だけ失敗する | HTTPRoute の matches と backendRefs |

## 2. ネットワーク操作

```bash
# IPアドレスの確認
ip link
ip a

# NICにIPアドレスの追加
ip addr add 192.168.1.11/24 dev eth0

# ルーティングテーブルの設定
route
ip route add 192.168.2.0/24 via 192.168.1.1

# フォワーディングの設定
# /etc/sysctl.d/k8s.conf に net.ipv4.ip_forward = 1 を設定
sudo sysctl --system

cat /proc/sys/net/ipv4/ip_forward
# 期待値は 1
```

```bash
# 名前解決
cat /etc/nsswitch.conf

cat /etc/resolv.conf
# 表示例 nameserver 192.168.1.100
```

```bash
# ネットワーク名前空間の設定
ip netns add red

# ネットワーク名前空間内でip linkを実行
ip netns exec red ip link

# vethペアを作成する
ip link add veth-red type veth peer name veth-host
ip link set veth-red netns red
ip netns add blue
ip link set veth-host netns blue

# 別の演習例（red が存在し、veth-red が未作成の状態から開始）
# Linux Bridgeを作成
ip link add v-net-0 type bridge
ip link
ip link set dev v-net-0 up

# Linux Bridgeとvethを接続
ip link add veth-red type veth peer name veth-red-br
ip link set veth-red netns red # NSに接続
ip link set veth-red-br master v-net-0 # bridgeに接続
ip addr add 192.168.15.5/24 dev v-net-0
```

- SNAT

```bash
# iptablesの場合
iptables -t nat -A POSTROUTING -s 192.168.15.0/24 -j MASQUERADE

# nftablesの場合
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority srcnat; }'
sudo nft add rule ip nat postrouting ip saddr 192.168.15.0/24 masquerade
```

- PREROUTING
    - 外から入ってきたパケットがルーティング判断される前に通る chain
- OUTPUT
    - その Linux ホスト自身のプロセスが生成した通信が通る chain

### よくあるトラブル

- netmaskがない

```bash
# NG
ip -n red addr add 192.168.1.10 dev veth

# OK
ip -n red addr add 192.168.1.10/24 dev veth
```

- interfaceを上げる

```bash
ip -n red link set veth up # 仮想NIC
ip -n red link set lo up # ループバックアドレス
ip link set veth-red-br up # ブリッジvethをUP
ip link set v-net-0 up # ホストvethをup
```

- nftablesを設定

```bash
# nftablesの確認
sudo nft list ruleset
sudo iptables -L -n -v # iptablesの場合

# firewalldで確認する
sudo firewall-cmd --state
sudo firewall-cmd --list-all
```

- リッスンポートを見る

```bash
ss -lntup
```

## 3. CNI

- kubeletでのランタイム確認

```
cat /var/lib/kubelet/config.yaml

containerRuntimeEndpoint: unix:///var/run/containerd/containerd.sock
```

- CNIのパス

```bash
ls /opt/cni/bin/

ls /etc/cni/net.d/
```

## 4. 名前解決

```
# サービス
# Headlessも同様に名前が振られるが、IPアドレス解決はPodのIPになる
<Svc>.<Namespace>.svc.cluster.local

# Podを直接指す
<Pod>.<Svc>.<Namespace>.svc.cluster.local

# IPアドレス
1-2-3-4.<Namespace>.pod.cluster.local
```

## 5. Gateway API

### Gateway Class

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: example-class
spec:
  controllerName: example.com/gateway-controller
```

### Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
spec:
  gatewayClassName: example-class
  listeners:
  - name: http
    protocol: HTTP
    port: 80
```

### HTTP Route

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-httproute
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "www.example.com"
  rules:
  # ルール1: /api かつヘッダーあり (最も具体的)
  - matches:
      - path: { type: PathPrefix, value: /api }
        headers: [{ name: "version", value: "v2" }]
    backendRefs:
    - name: api-v2-service
      port: 80

  # ルール2: /api のみ (一般的)
  - matches:
      - path: { type: PathPrefix, value: /api }
    backendRefs:
    - name: api-v1-service
      port: 80
```

## 6. CKA 想定問題と解答

### Q1. red 内で同一サブネットへ届かない場合、何を確認するか。

<details>
<summary>解答</summary>

`ip -n red addr` でアドレスとプレフィックス、`ip -n red link` でリンク状態、`ip -n red route` で経路を確認する。対向の veth と bridge も確認する。

</details>

### Q2. この章の HTTPRoute で /api を v2 に送る条件は？

<details>
<summary>解答</summary>

Host が www.example.com で、パスが /api に前方一致し、version ヘッダーが v2 のとき。ヘッダー条件が合わなければ例の v1 側が候補になる。

</details>

## 7. 復習チェック

- [ ] CNI の設定と実行ファイルの場所を確認する
- [ ] Service の完全修飾ドメイン名を組み立てる

## 参考資料

- [Kubernetes 公式ドキュメント（Network）](https://kubernetes.io/docs/concepts/services-networking/)

[学習ノート一覧に戻る](../../README.md)
