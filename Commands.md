# コマンド一覧

コマンドの利用可否はサーバーのパーミッション設定にも左右されます。権限を特に設定していない場合、通常のプレイヤーが使えるコマンドと OP 向けコマンドがあります。ゲーム内で `/commandlist`（別名 `/commands`）を実行すると、利用可能なコマンドを GUI で確認できます。

## 用途から探す

| 用途 | コマンド例 |
|---|---|
| ヘルプやガイドを見る | `/help`、`/guide` |
| 別サーバーへ移動する | `/life`、`/resource`、`/event`、`/townserver` |
| アイテムを処分・保護する | `/trash`、`/protect`、`/dropprotect`、`/trashprotect` |
| 地図や利用可能なコマンドを探す | `/maplist`、`/commandlist` |
| 投票サイトを確認する | `/vote` |
| ダメージ表示を切り替える | `/damagelog` |
| 管理者向け機能を確認する | `/lifecoreconfig`、`/lifecoreutil`、`/worldcreate` |

## 情報・一覧

| コマンド | 別名 | 用途・使用例 |
|---|---|---|
| `/help` | — | ヘルプを表示します。例: `/help` |
| `/guide` | — | ガイドブックを入手します。例: `/guide` |
| `/wiki` | — | Wiki のリンクを表示します。例: `/wiki` |
| `/website` | `/web`、`/webpage`、`/hp`、`/homepage` | 公式サイトのリンクを表示します。例: `/website` |
| `/vote` | — | 投票サイトへのリンクを表示します。例: `/vote` |
| `/commandlist` | `/commands` | 利用可能なコマンドを GUI で確認します。例: `/commandlist` |
| `/maplist` | `/maps` | 地図一覧を開きます。例: `/maplist` |
| `/rank` | — | ランク情報を表示します。例: `/rank`（通常は OP 向け） |
| `/debt [uuid]` | — | 借金情報を表示します。例: `/debt`。他人の情報を見るには `lifecore.debt.others` が必要です。 |
| `/damagelog` | — | ダメージログの表示を切り替えます。例: `/damagelog` |

## サーバー移動・テレポート

| コマンド | 別名 | 移動先・備考 |
|---|---|---|
| `/life` | — | Life サーバー |
| `/resource` | `/liferesource` | LifeResource |
| `/event` | `/lifeevent` | LifeEvent |
| `/build` | `/lifebuild` | LifeBuild（通常は OP 向け） |
| `/townserver` | `/towns`、`/lifetown` | LifeTown |
| `/travel` | `/lifetravel` | LifeTravel（通常は OP 向け） |
| `/pve` | `/lifepve` | 設定により、ダンジョンロビーへのサーバー移動または `pve-teleport` へのテレポートになります。 |
| `/pve0` ～ `/pve3` | `/lifepve0` ～ `/lifepve3` | LifePvE 各サーバー（通常は OP 向け） |
| `/tutorial` | — | チュートリアル地点へ移動します（通常は OP 向け）。 |

使用例: `/resource` でリソースサーバーへ移動します。移動先はサーバー構成に依存します。

## アイテム・インベントリ

詳しい保護条件は[アイテム保護](Item-protection)を参照してください。

| コマンド | 別名 | 用途・使用例 |
|---|---|---|
| `/trash` | `/gomi` | ゴミ箱を開きます。例: `/trash` |
| `/dropprotect` | — | レア度・PvEレベルの条件ごとにドロップ保護を GUI で切り替えます。例: `/dropprotect` |
| `/trashprotect` | `/gomiprotect` | レア度・PvEレベルの条件ごとにゴミ箱保護を GUI で切り替えます。例: `/trashprotect` |
| `/protect` | — | 手に持ったアイテムの種類について、ドロップとゴミ箱の保護を切り替えます。例: アイテムを持って `/protect` |
| `/dropnotify` | — | アイテムをドロップしたときの通知を切り替えます。例: `/dropnotify` |
| `/petclick` | `/migikuristopman` | ペットへのスニーク右クリックを防ぐ設定を切り替えます。例: `/petclick` |
| `/mmid [player]` | `/mythictype` | 手持ちアイテムの MythicMobs ID を表示します。通常は OP 向け。 |
| `/iteminfo` | — | 手持ちアイテムの詳細情報を表示します。通常は OP 向け。 |
| `/itemcompare` | `/itemdiff` | メインハンドとオフハンドのアイテムデータを比較します。 |
| `/inventorysorter` | `/is` | インベントリ整理の有効・無効を切り替えます。 |
| `/givedice` | — | 抽選ダイスのアイテムを入手します（通常は OP 向け）。 |
| `/antidrop [add\|remove\|list] [world]` | — | アイテムドロップ禁止ワールドを管理します（管理者向け）。 |

## その他のプレイヤー向けコマンド

| コマンド | 用途・使用例 |
|---|---|
| `/kiai` | 気合を使います。例: `/kiai` |
| `/ngword (add\|remove\|list)` | 自分の NG ワードを管理します。例: `/ngword list` |
| `/fixtime` | Autorank のプレイ時間を修正します（クールダウンあり）。 |
| `/townconfig` | 町の設定を変更します。 |
| `/gclistenerrestartextendtimecommand` | GC 検知による再起動の延長投票に参加します。5人の投票で15分延長されます。 |

## 管理者向けコマンド

| コマンド | 用途・使用例 |
|---|---|
| `/lifecoreconfig` | 領域などを設定します。範囲指定用ワンドの取得例: `/lifecoreconfig wand` |
| `/lifecoreutil <subcommand>` | 管理用ユーティリティです。サブコマンドごとに `lifecore.lifecoreutil.<サブコマンド名>` の権限が必要です。例: `/lifecoreutil onlineReward reload` |
| `/worldcreate <name> <environment> [options]` | ワールドを作成します。例: `/worldcreate test NORMAL -d EASY`。別名は `/wc` です。 |
| `/schedulerestart <minutes>` | 再起動を予約します。 |
| `/firstjoinplus [reload\|setspawn\|debug]` | 初参加時の処理を管理します。別名は `/fjp` です。 |
| `/servermoney` | サーバーのお金を表示します。 |
| `/respawn <player>` | 指定プレイヤーをリスポーンさせます。 |
| `/debugvote <player> [service]` | 投票処理をテストします。 |
| `/noob` | 初参加メッセージを流します。 |

管理コマンドの利用には個別のパーミッションが必要です。詳細なサブコマンドや権限はサーバー管理者に確認してください。`lifecore.*` はほぼすべての LifeCore コマンドを含みます。
