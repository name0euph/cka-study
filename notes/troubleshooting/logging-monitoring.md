# メトリクスとコンテナログの確認

- 学習日: 記録なし（元ノート最終更新日 2026-05-06）
- CKA 分野: Logging and Monitoring / メトリクスとコンテナログの確認
- 状態: 学習メモ整理済み（実機演習の実施状況は未確認）

## 1. 学習の要点

CPU とメモリの使用量は top で、その時にアプリケーションが出力した内容は logs で調べる。再起動を挟んだときは、どのコンテナのどの起動回を見ているかを意識する。

| 調べること | 最初に使うコマンド |
| --- | --- |
| 今の CPU・メモリ使用量 | `kubectl top pod` |
| コンテナの出力 | `kubectl logs` |
| 終了理由と再起動回数 | `kubectl describe pod` |

## 2. Metrics Server

Metrics Server は kubelet から使用量を収集し、直近の値をメモリに保持する。cAdvisor 由来の値を使う場合の経路は cAdvisor → kubelet → Metrics Server。

```bash
kubectl top node
kubectl top pod
```

## 3. コンテナを絞って確認する

```bash
kubectl top pod -n dev web --containers
kubectl logs -n dev web -c api --tail=50
kubectl logs -n dev web -c api --previous
kubectl describe pod -n dev web
```

再起動回数と Last State を確認し、終了時刻付近のログを読む。top が値を返さない場合は、他の Pod でも同じ症状か確認する。

## 4. CKA 想定問題と解答

### Q1. 全 Namespace から CPU 使用量の多い Pod を探せ。

<details>
<summary>解答</summary>

`kubectl top pod -A --sort-by=cpu`。先頭の Namespace と Pod 名を控え、コンテナ別の値を調べる。

</details>

### Q2. 再起動直前の api コンテナの出力を dev で確認せよ。

<details>
<summary>解答</summary>

`kubectl logs -n dev web -c api --previous`。直前のコンテナのログが残っている場合に取得できる。

</details>

## 5. 復習チェック

- [ ] ノードと Pod の使用量を分けて調べる
- [ ] 現在と直前のログを比較する

## 参考資料

- [Kubernetes 公式ドキュメント（Logging and Monitoring）](https://kubernetes.io/docs/tasks/debug/debug-application/)

[学習ノート一覧に戻る](../../README.md)
