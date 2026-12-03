# LifeCore Wiki

LifeCore は、アジ鯖 Life サーバー向けの Paper プラグインです。サーバー間の移動、ゴミ箱、アイテム保護、カスタムブロック、オンライン報酬などの機能を提供します。

## 用途から探す

| したいこと | ページ・コマンド |
|---|---|
| 使えるコマンドを調べる | [コマンド一覧](Commands) またはゲーム内の `/commandlist` |
| アイテムを誤って捨てないようにする | [アイテム保護](Item-protection)、`/dropprotect`、`/trashprotect`、`/protect` |
| ゴミ箱を使う | `/trash`（別名 `/gomi`） |
| 別の Life サーバーへ移動する | `/life`、`/resource`、`/event`、`/townserver` など |
| 設定ファイルやオンライン報酬を確認する | [設定ファイル](Configuration) |
| 地図の一覧を開く | `/maplist`（別名 `/maps`） |

## 主な機能

- **サーバー移動**: Life 系サーバーへの移動コマンドを提供します。行き先や `/pve` の動作はサーバー設定に依存します。
- **ゴミ箱**: `/trash` でゴミ箱を開き、アイテムを処分できます。換金額は設定で管理されます。
- **アイテム保護**: レア度・PvEレベルやアイテムの種類に応じて、ドロップやゴミ箱から保護します。
- **オンライン報酬**: 有効にしたサーバーで、設定した周期に応じて報酬を配布します。報酬の履歴はデータベースで管理されます。
- **カスタムブロックなど**: Life サーバー固有のブロックやアイテム関連機能を提供します。

## 動作環境

- Minecraft 1.21.11（このブランチ）／Paper
- Java 21
- 必須プラグイン: AziPluginMessaging
- 任意連携: MythicMobs、ItemStash、Rarity、LifePvELevel、Townia、Votifier、MyPet、Autorank、Statz、RyuZUPluginChat、JoinFilter、Multiverse-Core など

任意プラグインがない場合、その連携を必要とする機能は利用できないことがあります。

## ページ

- [コマンド一覧](Commands)
- [アイテム保護](Item-protection)
- [設定ファイル](Configuration)
