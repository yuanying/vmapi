---
name: vmapi
description: vmctl で libvirt の VM を作成・一覧・起動・停止・削除する。SSH 接続、状態・IP・持ち主・使用量の確認、スナップショットの作成・復元・削除にも使う。
---

# vmctl で VM を扱う

宛先、token の置き場所、SSH 鍵、台数・大きさの上限は環境の手引きに従う。VM は全員が見られるが、起動・停止・削除とスナップショットの作成・復元・削除は持ち主（作成時の token の利用者）と管理者だけができる。

未導入なら `go install github.com/yuanying/vmapi/cmd/vmctl@latest`（タグで版を指定可）、または GitHub Releases の `vmctl_<版>_<OS>_<アーキテクチャ>.tar.gz` を展開して `PATH` に置く。書式は `vmctl --help`。

## 宛先と token

組み込みの宛先は環境によっては違うので、**毎回明示する**。まずは呼び出しごとに環境変数で渡し、`whoami` の `user` と `admin` を確かめる。以下、この指定は省略する。

```bash
VMCTL_SERVER="$SERVER" VMCTL_TOKEN="$TOKEN" vmctl -o json whoami
```

- 宛先の優先順は `--server`、`VMCTL_SERVER`、組み込み値。
- devbox proxy の Bearer token は `--token-file` のファイル、`VMCTL_TOKEN`、`VMCTL_TOKEN_FILE` のファイル、`$XDG_CONFIG_HOME/vmctl/token`（環境変数が未設定なら `~/.config/vmctl/token`）の順。値を引数や履歴に残さない。
- **token でその利用者の全 VM を操作できる。** ファイルは手元に残るので共有・使い捨て環境では使わない。保存するなら `chmod 600`。グループ・その他に権限があると拒まれる。

## 結果の見方

- 判断やスクリプトには表でなく `-o json` を使う。`-o`・`--server`・`--token-file` はサブコマンドの前に置く。
- 終了コードは成功 `0`、API・通信失敗 `1`、使い方の誤り `2`。API エラーは標準エラーの `vmctl: <code>: <message>` を見る。`permission_denied` なら変更なし。`unavailable`（libvirt・イメージ取得の失敗）は時間をおけば通ることがある。
- `vmctl -o json get demo` は VM 1 台を返す。`state` は `running`・`shut_off`・`shutting_down`・`paused`・`crashed`・`suspended`・`unknown`。値は増えうる。

### 自分の使用量

`whoami` の `user` を `vmctl -o json list --owner <利用者>` に渡す（`--owner` なしならホスト全体）。`vms` 配列の長さが台数。各 VM の `vcpus`・`memory_mib`・`disk_gib` を項目ごとに合計する。上限と比べる前に、停止中の VM を含めるか環境の決まりを確かめる。ディスクは停止中も場所を取る。

## 作成と SSH

VM・スナップショットの名前は英小文字で始め、英小文字・数字・ハイフンで 63 字以内（末尾のハイフンは不可）。VM 名はホスト全体で一意で、ホスト名にもなる。

- `vmctl images` の `NAME`（JSON は `images[].name`）からイメージを選ぶ。既定は 2 vCPU・メモリ 2048 MiB・ディスク 20 GiB。ディスクはイメージ以上の大きさが必要。
- IP は空いている最小のアドレスが応答の `ip` に出る。`--ip` で指定すると、範囲外は `invalid_argument`、使用中は `ip_in_use`。空きがなければ `ip_exhausted`。
- `--user-data` に cloud-init のファイル（`-` なら標準入力）を渡す。内容は検査されない。作成リクエストの本文全体で 1 MiB まで。ホスト名とネットワークはサーバーが設定するので書かない。SSH 用の利用者と公開鍵の例：

```yaml
#cloud-config
users:
  - name: alice
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAA...example alice@example
```

### 作成を途中で切らない

初回のイメージ取得は応答まで数分かかることがある。`vmctl` 自体に時間制限はないが、Ctrl-C・SIGTERM・呼び出し元のタイムアウトで接続が切れると、サーバーは取得ごと作成を取り消す。次は取得からやり直しになる。

**短時間で打ち切るツールで直接呼ばず、長時間動かせるバックグラウンドで実行し、終了通知か終了コードを待つ。**

```bash
vmctl -o json create demo --image "$IMAGE" --user-data cloud-config.yaml > demo.json 2> demo.err
echo "exit=$?"
```

- **待っている間に同じ名前で再送しない。** 重複の判定はイメージ取得後なので、後から片方が `already_exists` になる。
- `1` なら `demo.err` を見る。失敗・中断後は **`vmctl -o json get demo` で `not_found` を確かめてから** やり直す。
- `0` なら `demo.json` に起動した VM がある。`running` でも cloud-init が鍵を入れ終わるまでは SSH できない。`ssh alice@"$(jq -r .ip demo.json)"` が通らなければ少し待って試す。

## 停止

`vmctl stop demo` はゲストに停止を頼むだけで、停止済みでも成功する。`vmctl -o json get demo` の `state` が `shut_off` になるまで待つ。決めた時間内に止まらなければ `vmctl stop --force demo` で即座に電源を切る。

## スナップショット

- 稼働中の `vmctl snapshot create demo before-upgrade` はメモリも保存し、その間 VM が一時停止する。メモリが大きいほど長い。
- `vmctl snapshot revert demo before-upgrade` は取得時の稼働・停止状態に戻し、**取得後の書き込みは失われる**。復元先の状態は `vmctl snapshot list demo` の `VM STATE`（JSON は `vm_state`）で確かめる。

## VM の削除

1. **`vmctl -o json get demo` で名前と持ち主を確かめ、IP を控える。**
2. `vmctl delete demo` は確認なしで稼働中でも電源を切り、ディスクも全スナップショットも消す。**取り消せない。** `snapshot delete` と同じく成功時は無出力なので終了コードで判断する。
3. 削除後は `ssh-keygen -R "$IP"` と `ssh-keygen -R demo` で手元の `known_hosts` から IP と名前を消す。IP が再利用されると鍵の不一致で SSH が止まるため。
