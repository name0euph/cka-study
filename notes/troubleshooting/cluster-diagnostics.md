# クラスタ障害の切り分け

- 学習日: 記録なし（元ノート最終更新日 2026-05-16）
- CKA 分野: Troubleshooting / クラスタ障害の切り分け
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

最初に影響範囲を確認する。API 全体に接続できない場合はコントロールプレーン、特定ノードに偏る場合はそのノードの kubelet、Pod のネットワーク作成だけが失敗する場合は CNI から調べる。

| 影響範囲 | 最初に確認すること |
| --- | --- |
| API に接続できない | 接続先、kubelet、API Server のコンテナ状態 |
| 単一ノードが NotReady | Node の Conditions、kubelet のログ、ディスク使用率 |
| Pod のネットワーク作成に失敗 | Events、CNI の設定とバイナリ |

## 2. Control plane

kubeadm で構築した場合は、まず kubelet と Static Pod を確認する。

```bash
systemctl status kubelet
ls /etc/kubernetes/manifests/
sudo crictl ps -a
```

各コンポーネントを systemd サービスとして管理している場合の確認例

```bash
systemctl status kubelet

systemctl status kube-apiserver

systemctl status kube-controller-manager

systemctl status kube-scheduler
```

- unit ファイルの配置例。実際の設定は `systemctl cat kubelet` で確認する。

```text
# systemdでの起動設定
/usr/lib/systemd/system/kubelet.service
/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf
```

## 3. Node

```bash
kubectl get no

top
df -h

systemctl status kubelet
journalctl -u kubelet

openssl x509 -in /var/lib/kubelet/worker-1.crt -text

cat /var/lib/kubelet/config.yaml
```

## 4. Network

```bash
# CNI設定の確認
ls -l /etc/cni/net.d/
# 10-weave.conflistなどを確認

# CNIバイナリー
ls -l /opt/cni/bin
```

## 5. CKA 想定問題と解答

### Q1. worker-1 だけが NotReady のとき、最初に何を見るか。

<details>
<summary>解答</summary>

`kubectl describe node worker-1` の Conditions と Events を読み、対象ノードの `journalctl -u kubelet -n 100` と時刻を照合する。ディスク不足なら `df -h` も確認する。

</details>

### Q2. FailedCreatePodSandBox と CNI のエラーが出た。どこを調べるか。

<details>
<summary>解答</summary>

該当ノードの `/etc/cni/net.d/` の設定で指定されたプラグインと `/opt/cni/bin/` の実体を比較し、kubelet のログで失敗した処理を特定する。

</details>

## 6. 復習チェック

- [ ] systemd と Static Pod の調査方法を使い分ける
- [ ] ノードの状態とログを時刻で照合する

## 参考資料

- [Kubernetes 公式ドキュメント（Troubleshooting）](https://kubernetes.io/docs/tasks/debug/debug-cluster/)

[学習ノート一覧に戻る](../../README.md)
