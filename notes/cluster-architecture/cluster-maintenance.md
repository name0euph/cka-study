# ノード保守と etcd のバックアップ

- 学習日: 記録なし（元ノート最終更新日 2026-05-12）
- CKA 分野: Cluster Maintenance / ノード保守と etcd のバックアップ
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

保守作業は退避、更新、復帰の順に区切る。バックアップは保存したファイルの場所と復元後のデータディレクトリを記録し、etcd の起動設定と突き合わせる。

| 作業 | 既存の Pod への影響 |
| --- | --- |
| cordon | 既存の Pod はそのまま残る |
| drain | 退避できる Pod を退避し、ノードをスケジュール対象から外す |
| uncordon | 新規配置を再開する。退避済みの Pod が自動で戻るとは限らない |

## 2. ノードの退避と復帰

`--delete-emptydir-data` を指定すると emptyDir のデータが失われる。退避前に保存の要否と PodDisruptionBudget を確認する。

```bash
kubectl drain node-name --ignore-daemonsets --delete-emptydir-data

kubectl cordon node-name
kubectl uncordon node-name
```

## 3. クラスターバージョンアップ

更新対象は kube-apiserver、controller-manager、kube-scheduler、kubelet、kube-proxy。許容されるバージョン差は対象リリースの [Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/) で確認する。以下は v1.35 の学習例。

- kubeadmでアップグレード

```bash
# リポジトリの登録
vi /etc/apt/sources.list.d/kubernetes.list

# deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /

# リポジトリの更新
sudo apt update
```

```bash
# パッケージの確認
apt-cache madison kubeadm
# kubeadmをアップグレード
sudo apt-get install -y kubeadm=1.35.0-1.1

# アップグレード情報を出力
kubeadm upgrade plan

# コントロールプレーンのコンポーネント（Static Pod）のアップグレード
kubeadm upgrade apply v1.35.0
# kubelet は systemd 管理のため別に更新する

# kubeletとkubectlのアップグレード
# パッケージの確認
apt-cache madison kubelet kubectl

apt-get install -y kubectl=1.35.0-1.1
apt-get install -y kubelet=1.35.0-1.1
```

## 4. Backup

- API からの一覧取得（全リソースのバックアップにはならない）

```bash
kubectl get all -A -o yaml
```

- etcd

```bash
# コントロールプレーンでスナップショットを作成
etcdctl \
 --endpoints=https://127.0.0.1:2379 \
 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
 --cert=/etc/kubernetes/pki/etcd/server.crt \
 --key=/etc/kubernetes/pki/etcd/server.key \
 snapshot save snapshot.db

```

### 復元時の確認

以下は systemd 管理の旧構成の記録。kubeadm の Static Pod 構成ではマニフェストを確認する。保存したファイルと復元元を合わせ、利用バージョンの復元ツールを確認してから作業する。

```bash
# リストア時
# kube-apiを停止
systemctl stop kube-apiserver

# リストア
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
     --name=master \
     --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
     --data-dir /var/lib/etcd-from-backup \
     --initial-cluster=master=https://127.0.0.1:2380 \
     --initial-cluster-token etcd-cluster-1 \
     --initial-advertise-peer-urls=https://127.0.0.1:2380 \
     snapshot restore /opt/snapshot-pre-boot.db

# サービスの再起動
systemctl daemon-reload
systemctl restart etcd
systemctl start kube-apiserver

# スナップショットから別ディレクトリに復元する例
etcdutl snapshot restore snapshot.db \
 --data-dir /var/lib/etcd-restored
```

### Static Pod の引数とマウント先の抜粋

```text
# Update --data-dir to use new target location
 --data-dir=/var/lib/etcd-from-backup

# Update new initial-cluster-token to specify new cluster
 --initial-cluster-token=etcd-cluster-1

      volumeMounts:
          - mountPath: /var/lib/etcd-from-backup
            name: etcd-data
          - mountPath: /etc/kubernetes/pki/etcd
            name: etcd-certs
   hostNetwork: true
   priorityClassName: system-cluster-critical
   volumes:
   - hostPath:
       path: /var/lib/etcd-from-backup
       type: DirectoryOrCreate
     name: etcd-data
   - hostPath:
       path: /etc/kubernetes/pki/etcd
       type: DirectoryOrCreate
     name: etcd-certs
```

## 5. CKA 想定問題と解答

### Q1. 既存 Pod は残したまま worker01 への新規配置を止め、後で戻せ。

<details>
<summary>解答</summary>

`kubectl cordon worker01` を実行し、`kubectl get nodes` で SchedulingDisabled を確認する。復帰時は `kubectl uncordon worker01` を使う。

</details>

### Q2. 復元先を変えたのに古いデータが見える。どこを調べるか。

<details>
<summary>解答</summary>

etcd の `--data-dir` とコンテナの mountPath、ホストの hostPath をたどり、復元先を実際にマウントしているか確認する。

</details>

## 6. 復習チェック

- [ ] drain 前に退避条件とローカルデータの扱いを調べる
- [ ] kubeadm と kubelet の更新手順を区別する

## 参考資料

- [Kubernetes 公式ドキュメント（Cluster Maintenance）](https://kubernetes.io/docs/tasks/administer-cluster/)

[学習ノート一覧に戻る](../../README.md)
