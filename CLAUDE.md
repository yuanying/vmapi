# vmapi

libvirt の上に置く、VM 単位の薄い HTTP API（サーバー `vmapi`）と、その CLI（`vmctl`）。

## 設計判断

実装に入る前に `docs/adr/` を読むこと（一覧は `docs/adr/README.md`）。ここに書かれた決定を覆す実装をしないこと。覆す必要が生じた場合は、先に ADR を追加または改訂する。

## 前提となる決定

- 扱うのは **VM 単位だけ**。クラスタやテンプレートは作らない（ADR 0001）
- 持ち主は `X-Devbox-User`。管理者は設定の `admins`。**事故を防ぐ線引きであり悪意への防御ではない**（ADR 0002）
- 状態は **libvirt のドメイン metadata だけ**。DB は持たない。metadata の無いドメインは一覧にも出さず、操作もしない（ADR 0003）
- VM の名前はホスト全体で一意で、ドメイン名とホスト名を兼ねる（ADR 0003）
- 呼ぶ側から XML・ファイルのパス・イメージの URL を受け取らない。vmapi のコンテナはホストの root 相当である（ADR 0004・0008）
- API の契約は `api/openapi.yaml`。**契約を変えるときは、実装より先にこのファイルを変える**（ADR 0007）
- 設定は `~/.config/vmapi/config.yaml`。項目は `docs/config.md`。リポジトリに実際の設定を置かない（ADR 0009）

## テストの層

- `make test` は Go のツールチェーンだけで通す。libvirt・root・ネットワークに触れない
- libvirt は `digitalocean/go-libvirt` の上にインターフェイスを置き、テストでは偽物に差し替える。持ち主と管理者だけが操作できること、metadata の無い VM を見せないこと、IP の払い出し（衝突の拒否、同時の作成）はこの層で確かめる
- `qemu-img`・`xorriso` などの外部のコマンドもインターフェイスの後ろに置き、テストでは渡す引数とファイルの中身を確かめる
- 実機の libvirt が要るテストを足すときは build tag で分け、`make test` からは呼ばない

## 開発の進め方

- 原則としてテスト駆動開発（TDD）。期待される入出力に基づきテストを先に書き、失敗を確認してから実装する
- 実装が終わったら `make fmt-check vet lint test tidy vuln` を通す。CI はこれらのターゲットを呼ぶだけである
- リンターの警告は潰す。どうしても潰せないものは `.golangci.yml` に理由を添えて除外する
- リリースは `vX.Y.Z` のタグを push して行う。Renovate の更新だけなら週次で自動にパッチ版が出る

## ドキュメント

`SKILL.md` を編集するときは [住人に渡す文書の基準](https://github.com/yuanying/penelope/blob/main/docs/resident-docs.md) に従う。

ドキュメントにソースコードを含めないこと。構造や挙動は文章と表で説明する。
