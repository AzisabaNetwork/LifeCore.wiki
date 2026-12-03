# 設定ファイル

LifeCore の設定ファイルは、サーバーの `plugins/LifeCore/` 以下にあります。設定項目は Minecraft のバージョンや導入プラグインによって利用できる機能が異なる場合があります。

## 用途から探す

| 変更したい内容 | 設定・操作 |
|---|---|
| サイトや投票ページのリンクを変える | `config.yml` の `website-url`、`wiki-url`、`unofficial-wiki-url`、`vote-url-jms`、`vote-url-mineportal` |
| `/pve` を移動コマンドとして使うか変える | `config.yml` の `use-pve-command-as-teleport` |
| ゴミ箱の換金額を変える | `config.yml` の `TrashMoneyPerItem`、`TrashMoneyPerSpecialItem`、`Trash.Items` |
| オンライン報酬を設定する | `config-online-reward.yml` |
| ドロップ・ゴミ箱保護を確認する | `drop-protect.yml`、`trash-protect.yml`、`mythic-item-protect.yml`（詳細は[アイテム保護](Item-protection)） |
| GC 検知による再起動を設定する | `config.yml` の `enable-gc-detector` など |

## ファイル一覧

| ファイル | 内容 | 変更方法 |
|---|---|---|
| `config.yml` | 一般設定、URL、ゴミ箱、GC 検知、データベース接続など | 手動編集 |
| `config-online-reward.yml` | オンライン報酬 | 手動編集。`/lifecoreutil onlineReward reload` で再読み込み |
| `drop-protect.yml` | `/dropprotect` のプレイヤー別設定 | プラグインが管理 |
| `trash-protect.yml` | `/trashprotect` のプレイヤー別設定 | プラグインが管理 |
| `mythic-item-protect.yml` | `/protect` のプレイヤー別設定 | プラグインが管理 |

保護設定ファイルは5分ごとと、プラグイン停止時に保存されます。サーバー稼働中に自動管理ファイルを手動編集すると、変更が上書きされる可能性があります。

## `config.yml` の主な項目

### 一般・サーバー移動

| キー | 説明 |
|---|---|
| `lp-server-name` | オンライン報酬の付与履歴に記録するサーバー名 |
| `enable-backup-item-tag` | `/townserver` 時にアイテムタグを退避し、参加時に復元するか |
| `use-pve-command-as-teleport` | `/pve` をサーバー移動ではなく、`pve-teleport` への `mvtp` テレポートとして使うか |
| `tutorial-teleport` / `pve-teleport` | `/tutorial` / `/pve` のテレポート先 |
| `spawnOnJoin` | 参加時にスポーンへ移動するか |
| `NonEndermanWorlds` | エンダーマンをスポーンさせないワールド |

### URL

| キー | 用途 |
|---|---|
| `website-url` | `/website` |
| `wiki-url` / `unofficial-wiki-url` | `/wiki` |
| `vote-url-jms` / `vote-url-mineportal` | `/vote` |

### ゴミ箱

| キー | 説明 |
|---|---|
| `TrashMoneyPerItem` | アイテム1個あたりの換金額 |
| `TrashMoneyPerSpecialItem` | `Trash.Items` に含まれるアイテム1個あたりの換金額 |
| `Trash.Items` | 特別な換金額を適用するアイテムの表示名 |

### GC 検知による自動再起動

| キー | 説明 |
|---|---|
| `enable-gc-detector` | GC 検知を有効にするか |
| `gc-threshold-max-minutes-between` | この時間以内に起きた GC を連続として扱う間隔（分） |
| `gc-threshold-count` | コマンド実行の判定に必要な連続 GC 回数 |
| `gc-triggered-command` | 条件成立時に実行するコマンド。`@delay <ticks> <command>` による遅延実行、`@schedulerestart <seconds>` による延長投票付き再起動予約に対応 |

延長投票は5人が投票すると15分延長されます。`lifecore.extend-time-immediately` を持つプレイヤーは、1人の投票で延長できます。

### その他

| キー | 説明 |
|---|---|
| `destroy-experience-orb-on-chunk-load` | チャンク読み込み時に経験値オーブを削除するか |
| `disable-item-frame-map-update` | 起動時に額縁内の地図を更新しないか |
| `adminSwordNotifyWebhookURL` / `adminSwordNotifyWebhookUsername` | 管理者用の剣が使用された際に通知する Discord Webhook |
| `http-server` | ルール同意用 HTTP サーバーの有効化・ポート・トークン |
| `database` | MariaDB / MySQL 接続設定 |
| `custom-model-data` / `custom-blocks` | カスタムモデルデータやカスタムブロックの設定 |
| `Rank` / `Help` | `/rank` / `/help` の表示内容 |

## オンライン報酬

`config-online-reward.yml` では報酬 ID ごとに周期、周期のずらし幅、配布する MythicMobs アイテムを設定します。初期状態では `enabled: false` です。

```yaml
enabled: false
rewards:
  diamond:
    interval: 3600
    offset: 0
    items:
      - id: ontime_diamond
        amount: 1
retentionDays: 7
```

`interval` は秒単位です。報酬は UNIX 時刻を周期で区切った区間ごとに付与され、`offset` で区間の開始をずらせます。例では1時間ごとの区間です。`rewards` のキーは報酬 ID として重複判定に使われるため、キーを変更すると別報酬として扱われます。

複数サーバーで有効にする場合は同じ設定にしてください。付与履歴はデータベースで管理されるため、同じ報酬が複数回付与されないようにできます。設定を変更したら `/lifecoreutil onlineReward reload` で再読み込みします。
