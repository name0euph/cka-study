# 永続ボリュームと StorageClass

- 学習日: 記録なし（元ノート最終更新日 2026-05-12）
- CKA 分野: Storage / 永続ボリュームと StorageClass
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

Pod は claimName で同じ Namespace の PVC を参照する。PVC が Pending なら、StorageClass、要求容量、アクセスモードとバインドのタイミングを順に確認する。

| 参照元 | 参照先 |
| --- | --- |
| コンテナの volumeMounts[].name | Pod の volumes[].name |
| volumes[].persistentVolumeClaim.claimName | 同じ Namespace の PVC の名前 |
| バインド済み PVC の spec.volumeName | クラスタ内の PV の名前 |

## 2. Persistent Volume

- PV

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  storageClassName: ""
  capacity:
    storage: 1Gi              # 容量
  accessModes:
    - ReadWriteOnce           # 1つのノードから読み書き可能
  hostPath:
    path: /mnt/data           # ホスト（ノード）上の実際の場所
```

- PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi            # PVの容量以下である必要がある
```

- PodでPVCを利用する

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: myfrontend
    image: nginx
    volumeMounts:
    - mountPath: "/var/www/html"
      name: mypd
  volumes:
  - name: mypd
    persistentVolumeClaim:
      claimName: my-pvc
```

- 直接PodでVolumeを使う

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
  - name: event-simulator
    image: kodekloud/event-simulator
    volumeMounts:
    - mountPath: /log              # コンテナ側のパス
      name: log-volume
  volumes:
  - name: log-volume
    hostPath:
      path: /var/log/webapp        # ホスト側のパス
      type: DirectoryOrCreate      # ディレクトリがなければ作成する設定（推奨）
```

## 3. StorageClass

以下は別の例。先ほどの 1Gi の PV は対象外。5Gi 以上でクラス名が一致する PV を別途用意する。

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-cost-storage
provisioner: kubernetes.io/no-provisioner # 環境に合わせたプロビジョナーを指定
reclaimPolicy: Retain                    # デフォルトはDeleteなので、安全のためにRetainを推奨
volumeBindingMode: WaitForFirstConsumer  # 利用する Pod の配置を考慮してバインドする
```

- PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: low-cost-storage  # SCの名前を指定
  resources:
    requests:
      storage: 5Gi
```

## 4. CKA 想定問題と解答

### Q1. 1Gi の PV に対し 5Gi の PVC が Pending になった。原因は？

<details>
<summary>解答</summary>

要求容量が PV の容量を超えている。例では StorageClass も異なる。`kubectl describe pvc my-pvc` で Events を確認し、条件に合う PV を用意する。

</details>

### Q2. WaitForFirstConsumer で PVC だけ作成した。何を確認するか。

<details>
<summary>解答</summary>

利用する Pod を作成済みか、その Pod が配置可能か確認する。例の no-provisioner では対応する PV も事前に必要になる。

</details>

## 5. 復習チェック

- [ ] claimName と PVC 名を対応させる
- [ ] Retain の場合のデータの扱いを説明する

## 参考資料

- [Kubernetes 公式ドキュメント（Storage）](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

[学習ノート一覧に戻る](../../README.md)
